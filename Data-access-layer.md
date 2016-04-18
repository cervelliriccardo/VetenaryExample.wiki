This is the library used to connect to database and read and write data.  
To save code writing i realized a mechanism to add parameters at put data commands by using the base class function and an enumerator to select which fields we want to send to db.  
Some code is following:

###BaseDAL
when read data from db and populate the entities, his property are set, so the entities state change to "edit". In this case the entity are not changed, them are set for the first initialization, so all the entities in the maps must be restored to view.  
To do this i realized, in the base class, a function that recursively resets all the objects and lists in the context.
```csharp
public enum SystemFields
    {
        validityStartDate,
        validityEndDate,
        lastModifiedBy,
        lastModifiedDate,
        deletedDate
    }

    public class BaseDAL
    {
        /// <summary>
        /// Reset the entities's status of the list. Recursively resets all the objects and lists of content objects
        /// </summary>
        /// <param name="objectList">List of object to reset</param>
        /// <remarks></remarks>
        static internal void ResetTransactionStateList(IEnumerable<IBaseEntity> objectList)
        {
            if (objectList != null)
            {
                foreach (IBaseEntity obj in objectList)
                {
                    obj.ResetTransactionState();
                    PropertyInfo[] properties = (PropertyInfo[])obj.GetType().GetRuntimeProperties();
                    foreach (PropertyInfo property in properties)
                    {
                        if ((typeof(string) != property.PropertyType) && typeof(System.Collections.IEnumerable).IsAssignableFrom(property.PropertyType))
                        {
                            ResetTransactionStateList((IEnumerable<IBaseEntity>)property.GetValue(obj));
                        }
                        else if ((typeof(string) != property.PropertyType) && typeof(IBaseEntity).IsAssignableFrom(property.PropertyType) && property.GetValue(obj) != null)
                        {
                            ((IBaseEntity)property.GetValue(obj)).ResetTransactionState();
                        }
                    }
                }
            }
        }
        /// <summary>
        /// This procedure adds the parameter for the common field at the sql command. It is used to pass value to SqlServer stored procedure
        /// </summary>
        /// <param name="sqlParameterCollection">the parameters list where add parameters to</param>
        /// <param name="obj2Add">the object implementing the IBaseEntity interface that contains the value to add</param>
        /// <param name="sysFieldsToAdd">List of the parameter type to be added</param>
        protected void AddSystemParameter(SqlParameterCollection sqlParameterCollection, IBaseEntity obj2Add, SystemFields[] sysFieldsToAdd)
        {
            foreach (SystemFields field in sysFieldsToAdd)
            {
                switch (field)
                {
                    case SystemFields.lastModifiedDate:
                        sqlParameterCollection.Add(new SqlParameter("@" + obj2Add.TablePrefix + "_LASTMODIFIEDDATE_P", SqlDbType.DateTime)).Value = obj2Add.lastModifiedDate.HasValue ? obj2Add.lastModifiedDate : (object)DBNull.Value;
                        break;
                    case SystemFields.deletedDate:
                        sqlParameterCollection.Add(new SqlParameter("@" + obj2Add.TablePrefix + "_DELETEDDATE_P", SqlDbType.DateTime)).Value = obj2Add.deletedDate.HasValue ? obj2Add.deletedDate : (object)DBNull.Value;
                        break;
                    case SystemFields.validityEndDate:
                        sqlParameterCollection.Add(new SqlParameter("@" + obj2Add.TablePrefix + "_VALIDITYENDDATE_P", SqlDbType.DateTime)).Value = obj2Add.validityEndDate.HasValue ? obj2Add.validityEndDate : (object)DBNull.Value;
                        break;
                    case SystemFields.validityStartDate:
                        sqlParameterCollection.Add(new SqlParameter("@" + obj2Add.TablePrefix + "_VALIDITYSTARTDATE_P", SqlDbType.DateTime)).Value = obj2Add.validityStartDate.HasValue ? obj2Add.validityStartDate : (object)DBNull.Value;
                        break;
                    case SystemFields.lastModifiedBy:
                        sqlParameterCollection.Add(new SqlParameter("@" + obj2Add.TablePrefix + "_LASTMODIFIEDBY_P", SqlDbType.Int)).Value = CommonData.userLogged.USER_ID_PK;
                        break;
                }
            }
        }
    }
```
###AnimalDAL
```csharp
public class AnimalDAL : BaseDAL
    {
        #region Getter
        /// <summary>
        /// Select the animal type from the database. It retrieve information in jSon format
        /// </summary>
        /// <param name="justValid">just not deleted value</param>
        /// <returns>List of AnimalType</returns>
        public static List<AnimalType> GetAnimalTypes(bool justValid = true)
        {
            SqlConnection con = new SqlConnection(CommonData.connectionString);
            List<AnimalType> animalTypes = new List<AnimalType>();
            try
            {
                using (con)
                {
                    using (SqlCommand cmd = new SqlCommand("GetAnimalTypes", con))
                    {
                        cmd.CommandType = CommandType.StoredProcedure;
                        cmd.Connection = con;
                        cmd.Parameters.Add(new SqlParameter("@justValid_p", SqlDbType.Int)).Value = justValid;
                        con.Open();

                        using (SqlDataReader reader = cmd.ExecuteReader())
                        {
                            StringBuilder sb = new StringBuilder();
                            while (reader.Read()) sb.Append(reader.GetSqlString(0).Value);

                            if (sb.Length > 0)
                            {
                                animalTypes = ReadAnimalTypeFromJson(sb.ToString());
                            }
                        }
                        return animalTypes;
                    }
                }
            }
            catch (System.Exception ex)
            {
                throw ex;
            }
            finally
            {
                con.Close();
            }
        }
        /// <summary>
        /// It deserializes the jSon string retrived from database in a List<AnimalType> form. 
        /// It resets the state of all the object in list to set it at view state
        /// </summary>
        /// <param name="source">jSon string</param>
        /// <returns>List of AnimalType structure</returns>
        public static List<AnimalType> ReadAnimalTypeFromJson(string source)
        {
            List<AnimalType> animTypes = null;
            if (source != null && source.Length > 0)
            {
                animTypes = JsonConvert.DeserializeObject<List<AnimalType>>(source);
                if (animTypes != null && animTypes.Count > 0)
                {
                    ResetTransactionStateList(animTypes);
                }
            }
            return animTypes;
        }
        #endregion
        #region Setter
        #region Animal
        public bool InsertAnimal(Animal obj2Add, SqlConnection conn = null, SqlTransaction tran = null)
        {
            bool Bret = false;
            SqlConnection connessione = null;
            SqlCommand cmd = new SqlCommand();

            try
            {
                if (conn == null)
                {
                    connessione = new SqlConnection();
                    connessione.ConnectionString = CommonData.connectionString;
                    connessione.Open();
                }
                else {
                    connessione = conn;
                }
                cmd.Connection = connessione;

                obj2Add.ANIM_CUST_ID = obj2Add.customer.CUST_ID_PK;

                cmd.CommandText = "ANIMAL_PR_I";
                cmd.CommandType = CommandType.StoredProcedure;

                cmd.Parameters.Add(new SqlParameter("@ANIM_CUST_ID_P", SqlDbType.Int)).Value = obj2Add.ANIM_CUST_ID;
                cmd.Parameters.Add(new SqlParameter("@ANIM_NAME_P", SqlDbType.NVarChar)).Value = obj2Add.ANIM_NAME;
                cmd.Parameters.Add(new SqlParameter("@ANIM_ANMT_ID_P", SqlDbType.Int)).Value = obj2Add.ANIM_ANMT_ID;
                cmd.Parameters.Add(new SqlParameter("@ANIM_BIRTHDATE_P", SqlDbType.DateTime)).Value = obj2Add.ANIM_BIRTHDATE.HasValue ? obj2Add.ANIM_BIRTHDATE : (object)DBNull.Value;
                cmd.Parameters.Add(new SqlParameter("@ANIM_ID_PK_P", SqlDbType.Int)).Direction = ParameterDirection.Output;
                //to add the lastModifiedBy, validityStartDate, validityEndDate parameter without write code
                base.AddSystemParameter(cmd.Parameters, obj2Add, new SystemFields[] { SystemFields.lastModifiedBy, SystemFields.validityStartDate, SystemFields.validityEndDate });

                if (tran == null)
                {
                    cmd.ExecuteNonQuery();
                    Bret = true;
                }
                else {
                    cmd.Transaction = tran;
                    cmd.ExecuteNonQuery();
                    Bret = true;
                }

                if (!Bret)
                    throw new Exception(string.Format(Properties.Resources.exDataEntryFailed, "Animal"));
                obj2Add.ANIM_ID_PK = int.Parse(cmd.Parameters["@ANIM_ID_PK_P"].Value.ToString());
                return Bret;
            }
            catch (Exception ex)
            {
                throw ex;
            }
            finally
            {
                if (conn == null)
                {
                    connessione.Close();
                }
            }
        }
        public bool UpdateAnimal(Animal obj2Upd, SqlConnection conn = null, SqlTransaction tran = null)
        {
            bool Bret = false;
            SqlConnection connessione = null;
            SqlCommand cmd = new SqlCommand();

            try
            {
                if (conn == null)
                {
                    connessione = new SqlConnection();
                    connessione.ConnectionString = CommonData.connectionString;
                    connessione.Open();
                }
                else {
                    connessione = conn;
                }
                cmd.Connection = connessione;
                cmd.CommandText = "ANIMAL_PR_U";
                cmd.CommandType = CommandType.StoredProcedure;

                cmd.Parameters.Add(new SqlParameter("@ANIM_ID_PK_P", SqlDbType.Int)).Value = obj2Upd.ANIM_ID_PK;
                cmd.Parameters.Add(new SqlParameter("@ANIM_CUST_ID_P", SqlDbType.Int)).Value = obj2Upd.ANIM_CUST_ID;
                cmd.Parameters.Add(new SqlParameter("@ANIM_NAME_P", SqlDbType.NVarChar)).Value = obj2Upd.ANIM_NAME;
                cmd.Parameters.Add(new SqlParameter("@ANIM_ANMT_ID_P", SqlDbType.Int)).Value = obj2Upd.ANIM_ANMT_ID;
                cmd.Parameters.Add(new SqlParameter("@ANIM_BIRTHDATE_P", SqlDbType.DateTime)).Value = obj2Upd.ANIM_BIRTHDATE.HasValue ? obj2Upd.ANIM_BIRTHDATE : (object)DBNull.Value;
                //to add the lastModifiedBy, validityStartDate, validityEndDate, deletedDate parameter without write code
                base.AddSystemParameter(cmd.Parameters, obj2Upd, new SystemFields[] { SystemFields.lastModifiedBy, SystemFields.validityStartDate, SystemFields.validityEndDate, SystemFields.deletedDate });

                if (tran == null)
                {
                    cmd.ExecuteNonQuery();
                    Bret = true;
                }
                else {
                    cmd.Transaction = tran;
                    cmd.ExecuteNonQuery();
                    Bret = true;
                }
                if (!Bret)
                    throw new Exception(string.Format(Properties.Resources.exDataUpdateFailed, "Animal"));
                return Bret;

            }
            catch (Exception ex)
            {
                throw ex;
            }
            finally
            {
                if (conn == null)
                {
                    connessione.Close();
                }
            }
        }
        .
        .
        .
}

```