# **Prefase**
I this example I would share technics used for a project at work. I had to realize a VB.net windows form application storing data in an Oracle server. I can’t use entity framework or other recent developing technics, so I realize manually an entity data model and context trying to maximize code reusing. 
At the same time i tried to use jSon query to retrieve data from database.

## **Database:**
For database design i used a naming convention to have unique table's and column's name.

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