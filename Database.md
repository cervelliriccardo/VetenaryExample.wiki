For database design i used a naming convention to have unique tables and columns names. Each table has a name prefix of 4 characters; this prefix must be unique. Every column of a table must start with his prefix, so every column name will be unique in the entire database.
The columns used for tables relation have name formed by the master table prefix and the detail table prefix.  
Following an example:  
![DB naming](https://github.com/cervelliriccardo/VetenaryExample/blob/master/ScriptDB/BdNameEs.JPG)

In order to have many table with common columns (used for developing optimization in this example), i created all the tables with 5 common system columns: _LASTMODIFIEDDATE, LASTMODIFIEDBY, DELETEDDATE, VALIDITYSTARTDATE, VALIDITYENDDATE._  
**_There is no sense to have validitystartdate, validityenddate for Customer, Animal or Treatments tables, but for this example we must have some fantasy._**

The Database scheme is following:
![Database Schema](https://github.com/cervelliriccardo/VetenaryExample/blob/master/ScriptDB/DBdiagram.png)

##jSon query
The idea was to select records from main table (such Customer) and, for each row, store the related rows of the detail tables in a single column in a jSon string format. To do that i created a function, for each detail table, that take as input a key value for the master table and returns a jSon string of the n-records related to that key.  
In Oracle there's no native support for jSon, so i had to write down the jSon string manually like following:
```sql
FUNCTION GetAnimalsByCustomer (CustomerId_P  IN NUMBER)
      RETURN CLOB
   IS
      jSonResult   CLOB;
   BEGIN
      SELECT    '['
             || DBMS_XMLGEN.CONVERT (
                   EXTRACT (
                      XMLAGG (
                         XMLELEMENT (
                            "anim",
                               '{ANIM_ID_PK: '
                            || anim.ANIM_ID_PK
                            || ',ANIM_NAME: '
                            || anim.ANIM_NAME
                            || ',ANIM_CUST_ID: "'
                            || anim.ANIM_CUST_ID
                            || '",ANIM_ANMT_ID: "'
                            || anim.ANIM_ANMT_ID
				|| '",'
                            || GetAnimalTypes (
                                  anim.ANIM_ANMT_ID)
                            || '",ANIM_BIRTHDATE: "'
                            || TO_CHAR (anim.ANIM_BIRTHDATE,
                                        'yyyy/mm/dd HH24:MI:SS')
			    || '",VALIDITYSTARTDATE: "'
                            || TO_CHAR (anim.ANIM_VALIDITYSTARTDATE,
                                        'yyyy/mm/dd HH24:MI:SS')
			    || '",VALIDITYENDDATE: "'
                            || TO_CHAR (anim.ANIM_VALIDITYENDDATE,
                                        'yyyy/mm/dd HH24:MI:SS')
			    || '",LASTMODIFIEDDATE: "'
                            || TO_CHAR (anim.ANIM_LASTMODIFIEDDATE,
                                        'yyyy/mm/dd HH24:MI:SS')
			    || '",LASTMODIFIEDBY: "'
                            || anim.LASTMODIFIEDBY
			    || '",'
                            || GetUserJsonstring (
                                  anim.LASTMODIFIEDBY)
			    || '",DELETEDDATE: "'
                            || TO_CHAR (anim.ANIM_DELETEDDATE,
                                        'yyyy/mm/dd HH24:MI:SS')
			    || ','
                            || GetTreatmentByAnimal (
                                  anim.ANIM_ID_PK)
                            || '},')
                         ORDER BY anim.ANIM_ID_PK),
                      '/anim/text()').getclobval (),
                   1)
             || ']'
                AS jsonAnimal
        INTO jSonResult
        FROM ANIM_ANIMAL anim
       WHERE     anim.ANIM_CUST_ID = CustomerId_P 
```

In Sql Server 2016 the correspondent query is:
```sql
ALTER FUNCTION [dbo].[GetAnimalsByCustomer] 
(
	@CustomerId int
)
RETURNS nvarchar(max)
AS
BEGIN
	DECLARE @Result nvarchar(max)

	SELECT @Result = (Select 
		anim.ANIM_ID_PK as [ANIM_ID_PK], 
		anim.ANIM_NAME as [ANIM_NAME],
		anim.ANIM_CUST_ID as [ANIM_CUST_ID],
		anim.ANIM_ANMT_ID as [ANIM_ANMT_ID],
		anmt.ANMT_ID_PK as [AnimalType.ANMT_ID_PK],
		anmt.ANMT_DESCRIPTION as [AnimalType.ANMT_DESCRIPTION],
		anim.ANIM_BIRTHDATE as [ANIM_BIRTHDATE],
		convert(date,anim.ANIM_VALIDITYSTARTDATE) as [VALIDITYSTARTDATE],
		convert(date,anim.ANIM_VALIDITYENDDATE) as [VALIDITYENDDATE],
		convert(date,anim.ANIM_LASTMODIFIEDDATE) as [LASTMODIFIEDDATE],
		anim.ANIM_LASTMODIFIEDBY as [LASTMODIFIEDBY],
		json_query(dbo.GetUserJsonstring(anim.ANIM_LASTMODIFIEDBY)) as [lastModifiedByUser],
		convert(date,anim.ANIM_DELETEDDATE) as [DELETEDDATE],
		json_query([dbo].[GetTreatmentByAnimal](anim.ANIM_ID_PK)) as [Treatments]		
	  from ANIM_ANIMAL anim 
	  join ANMT_ANIMALTYPE anmt on anim.ANIM_ANMT_ID = anmt.ANMT_ID_PK 
	 where anim.ANIM_CUST_ID = @CustomerId 
	for json path, INCLUDE_NULL_VALUES);
	
	if (@Result is null) 
	Begin
		set @Result = '[]';
	End;
	RETURN @Result;
END
```