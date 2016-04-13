# **Prefase**
I this example I would share technics used for a project at work. I had to realize a VB.net windows form application storing data in an Oracle server. I can’t use entity framework or other recent developing technics, so I realize manually an entity data model and context trying to maximize code reusing. 
At the same time i tried to use jSon query to retrieve data from database.

## **Database:**
For database design i used a naming convention to have unique tables and columns names. Each table has a name prefix of 4 characters; this prefix must be unique. Every column of a table must start with his prefix, so every column name will be unique in the entire database.
The columns used for tables relation have name formed by the master table prefix and the detail table prefix.
Following an example:

```sql
CREATE TABLE [dbo].[ANIM_ANIMAL](
	[ANIM_ID_PK] [int] IDENTITY(1,1) NOT NULL,
	[ANIM_CUST_ID] [int] NOT NULL,
	[ANIM_NAME] [nvarchar](20) NOT NULL,
	[ANIM_ANMT_ID] [int] NOT NULL,
	[ANIM_BIRTHDATE] [datetime] NULL,
	[ANIM_LASTMODIFIEDDATE] [datetime] NOT NULL,
	[ANIM_LASTMODIFIEDBY] [int] NOT NULL,
	[ANIM_DELETEDDATE] [datetime] NULL,
	[ANIM_VALIDITYSTARTDATE] [datetime] NULL,
	[ANIM_VALIDITYENDDATE] [datetime] NULL,
```
In order to have many table with common columns (used for developing optimization in this example), i created all the tables with 5 common system columns: _LASTMODIFIEDDATE, LASTMODIFIEDBY, DELETEDDATE, VALIDITYSTARTDATE, VALIDITYENDDATE._
There is no sense to have validitystartdate, validityenddate for Customer, Animal or Treatments tabel, but for this example we must apply some fantasy.

The Database scheme is following:


```sql
FUNCTION GetAnimalsByCustomer (CustomerId_P  IN NUMBER)
      RETURN CLOB
   IS
      jSonResult   CLOB;
   BEGIN
      SELECT    '['
             || DBMS_XMLGEN.CONanimERT (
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