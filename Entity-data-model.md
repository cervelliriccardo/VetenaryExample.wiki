Entity data model implements IEditableObject to manage transaction and datasource objects (backup data before edit and then commit or rollback the change). Implements ICloneable to give clone functionality and IEquatable to give compare functionality. Implements IBaseEntity for have access to common fields and functionality for all the entity in the model.

My purpose was to avoid to write code for reading from, and writing into, database for the common fields for all the entities. So through use of base class that has common fields, an interface to access this common property and capabilities, and inheritance of all the entity i just write this code in the base class.  
Following some code:

```csharp
/// <summary>
    /// Animal entity. Extends BaseEntity with Animal.EntityData table's model. 
    /// Implements ICloneable to give clone functionality and IEquatable to give compare functionality
    /// </summary>
    public class Animal : BaseEntity<Animal.EntityData>
    , ICloneable, IEquatable<Animal>
    {
        /// <summary>
        /// The model for table ANIM_ANIMAL. It extends BaseEntityData so it has the common system fields.
        /// Implements ICloneable to provide functionality to clone itself for backup scope
        /// </summary>
        public class EntityData : BaseEntityData, ICloneable
        {
            internal int _ANIM_ID_PK;
            internal int _ANIM_CUST_ID;
            internal Customer _customer;
            internal string _ANIM_NAME;
            internal int _ANIM_ANMT_ID;
            internal AnimalType _animalType;
            internal DateTime? _ANIM_BIRTHDATE;
            internal List<Treatment> _treatments = new List<Treatment>();

            /// <summary>
            /// This function clones the EntityData for data backup during BeginEdit() of IEditableObject
            /// </summary>
            /// <returns>A new Animal.EntityData</returns>
            public object Clone()
            {
                EntityData res = new EntityData();
                res._ANIM_ID_PK = this._ANIM_ID_PK;
                res._ANIM_CUST_ID = this._ANIM_CUST_ID;
                res._customer = (this._customer == null ? null : (Customer)this._customer.Clone());
                res._ANIM_NAME = this._ANIM_NAME;
                res._ANIM_ANMT_ID = this._ANIM_ANMT_ID;
                res._animalType = (this._animalType == null ? null : (AnimalType)this._animalType.Clone());
                res._ANIM_BIRTHDATE = this._ANIM_BIRTHDATE;
                res._treatments = (this._treatments == null ? null : treatmentsClone());
                this.CloneSystemData(res);
                return res;
            }
            /// <summary>
            /// It clones all the treatments entity related to this animal to have a backup of the treatments done
            /// </summary>
            /// <returns>A new List of Treatment</returns>
            private List<Treatment> treatmentsClone()
            {
                List<Treatment> newTreatments = new List<Treatment>();
                foreach (Treatment tr in this._treatments)
                {
                    newTreatments.Add((Treatment)tr.Clone());
                }
                return newTreatments;
            }
        }

        #region Constructor
        /// <summary>
        /// Constructor for json. The model deserialized from json uses this constructor that passes false as insert   parameter to base, so the entity is created in view state
        /// </summary>
        [JsonConstructor]
        protected Animal(int i) : base("ANIM", false)
        { }
        public Animal(bool insert = true) : base("ANIM", insert)
        { }
        public Animal() : base("ANIM", true)
        { }
        public Animal(int animalId, int customerId, bool insert = true) : base("ANIM", insert)
        {
            this.ANIM_ID_PK = animalId;
            this.ANIM_CUST_ID = customerId;
            if (insert) this.CurrentState = ObjectState.insert;
            else this.CurrentState = ObjectState.view;
        }
        #endregion
        #region Properties
        .
        .
        .
    }
```
###BaseEntityData
```csharp
/// <summary>
    /// This class contains standard information for historicized records and data validity control
    /// </summary>
    public abstract class BaseEntityData
    {
        internal DateTime? _validityStartDate = DateTime.Now;
        internal DateTime? _validityEndDate;
        internal int _lastModifiedBy;
        internal DateTime _lastModifiedDate = DateTime.Now;
        internal DateTime? _deletedDate;
        internal User _lastModifiedByUser;

        /// <summary>
        /// This function clone the system field part of the EntityData during the data backup
        /// </summary>
        /// <param name="cloned">the backup object</param>
        protected void CloneSystemData(BaseEntityData cloned)
        {
            cloned._lastModifiedBy = this._lastModifiedBy;
            cloned._lastModifiedDate = this._lastModifiedDate;
            cloned._deletedDate = this._deletedDate;
            cloned._validityEndDate = this._validityEndDate;
            cloned._validityStartDate = this._validityStartDate;
            cloned._lastModifiedByUser = (this._lastModifiedByUser == null ? null : (User)this._lastModifiedByUser.Clone());
        }
    }
```
###BaseEntity
```csharp
/// <summary>
    /// Enumeration for the object state
    /// </summary>
    public enum ObjectState
    {
        view,
        insert,
        edit,
        delete
    }
    /// <summary>
    /// The abstract class used as base for the classes that realize the entity data model.
    /// It extends MyEntityBase to Notify Property Changing and Changed
    /// It implements IEditableObject to manage transaction and datasource objects
    /// It implements IBaseEntity for have access to common fields and functionality for all the entity in the model
    /// </summary>
    /// <typeparam name="T">Is the class type of the structure for data encapsulation. 
    /// IT MAY EXTENDS OR NOT THE ABSTRACT CLASS BaseEntityData that has the common field  
    /// validityStartDate
    /// validityEndDate
    /// lastModifiedBy
    /// lastModifiedDate
    /// deletedDate
    /// lastModifiedByUser
    /// If the database's table has all or some of this fields, T extends BaseEntityData otherwise it doesn't extend it</typeparam>
    public abstract class BaseEntity<T> : MyEntityBase, IEditableObject
        , IBaseEntity where T : new()
    {
        #region LocalMembers
        //Prefix of the database tables name to uniquely identify the tables in the database
        private string _tablePrefix;
        //current state of the entity
        private ObjectState _currentState = ObjectState.view;
        //structure instance for data encapsulation
        internal T entData;
        //structure instance for backing up data before change
        private T BackupData;
        //the object is in transaction?
        private bool _inTxn = false;
        #endregion

        #region Constructor
        /// <summary>
        /// Entity constructor. The object could be created in view or insert mode. By default a new object is created in insert mode
        /// </summary>
        /// <param name="tablePrefix">Prefix of the database table</param>
        /// <param name="ins">insert mode, default true</param>
        public BaseEntity(string tablePrefix, bool ins = true)
        {
            if (tablePrefix.Length != 4)
                throw new ArgumentException("prefissoTab legth must be 4!");
            _tablePrefix = tablePrefix;
            entData = new T();
            if (ins)
            {
                this.CurrentState = ObjectState.insert;
            }
        }
        #endregion

        #region Proprietà di sistema
        /// <summary>
        /// In Base entity calss i couldn't know if generics T extends or less BaseEntityData, 
        /// so i provided the property that uses reflection to read the value of the validityStartDate field if present, 
        /// otherwise it returns null
        /// </summary>
        public System.DateTime? validityStartDate
        {
            get
            {
                if (typeof(T).BaseType == typeof(BaseEntityData))
                {
                    FieldInfo fld = typeof(T).GetField("_validityStartDate", BindingFlags.Instance | BindingFlags.NonPublic);
                    return (fld.GetValue(entData) as DateTime?);
                }
                else {
                    return null;
                }
            }
            set
            {
                if (typeof(T).BaseType == typeof(BaseEntityData))
                {
                    //OnPropertyChanging(new PropertyChangingEventArgs("validityStartDate"));
                    OnPropertyChanging();
                    FieldInfo fld = typeof(T).GetField("_validityStartDate", BindingFlags.Instance | BindingFlags.NonPublic);
                    fld.SetValue(entData, value);
                    OnPropertyChangedWidthStatus();
                }
                else {
                }
            }
        }
        /// <summary>
        /// In Base entity calss i couldn't know if generics T extends or less BaseEntityData, 
        /// so i provided the property that uses reflection to read the value of the validityEndDate field if present, 
        /// otherwise it returns null
        /// </summary>
        public System.DateTime? validityEndDate
        {
            get
            {
                if (typeof(T).BaseType == typeof(BaseEntityData))
                {
                    FieldInfo fld = typeof(T).GetField("_validityEndDate", BindingFlags.Instance | BindingFlags.NonPublic);
                    return (fld.GetValue(entData) as DateTime?);
                }
                else {
                    return null;
                }
            }
            set
            {
                if (typeof(T).BaseType == typeof(BaseEntityData))
                {
                    OnPropertyChanging();
                    FieldInfo fld = typeof(T).GetField("_validityEndDate", BindingFlags.Instance | BindingFlags.NonPublic);
                    fld.SetValue(entData, value);
                    OnPropertyChangedWidthStatus();

                }
                else {
                }
            }
        }
        /// <summary>
        /// In Base entity calss i couldn't know if generics T extends or less BaseEntityData, 
        /// so i provided the property that uses reflection to read the value of the lastModifiedBy field if present, 
        /// otherwise it returns null
        /// </summary>
        public int? lastModifiedBy
        {
            get
            {
                if (typeof(T).BaseType == typeof(BaseEntityData))
                {
                    FieldInfo fld = typeof(T).GetField("_lastModifiedBy", BindingFlags.Instance | BindingFlags.NonPublic);
                    return (fld.GetValue(entData) as int?);

                }
                else {
                    return null;
                }
            }
            set
            {
                if (typeof(T).BaseType == typeof(BaseEntityData))
                {
                    FieldInfo fld = typeof(T).GetField("_lastModifiedBy", BindingFlags.Instance | BindingFlags.NonPublic);
                    fld.SetValue(entData, value);
                }
                else {
                }
            }
        }
        /// <summary>
        /// In Base entity calss i couldn't know if generics T extends or less BaseEntityData, 
        /// so i provided the property that uses reflection to read the value of the lastModifiedDate field if present, 
        /// otherwise it returns null
        /// </summary>
        public System.DateTime? lastModifiedDate
        {
            get
            {
                if (typeof(T).BaseType == typeof(BaseEntityData))
                {
                    FieldInfo fld = typeof(T).GetField("_lastModifiedDate", BindingFlags.Instance | BindingFlags.NonPublic);
                    return (fld.GetValue(entData) as DateTime?);
                }
                else {
                    return null;
                }
            }
            set
            {
                if (typeof(T).BaseType == typeof(BaseEntityData))
                {
                    FieldInfo fld = typeof(T).GetField("_lastModifiedDate", BindingFlags.Instance | BindingFlags.NonPublic);
                    fld.SetValue(entData, value);
                }
                else {
                }
            }
        }
        /// <summary>
        /// In Base entity calss i couldn't know if generics T extends or less BaseEntityData, 
        /// so i provided the property that uses reflection to read the value of the deletedDate field if present, 
        /// otherwise it returns null
        /// </summary>
        public System.DateTime? deletedDate
        {
            get
            {
                if (typeof(T).BaseType == typeof(BaseEntityData))
                {
                    FieldInfo fld = typeof(T).GetField("_deletedDate", BindingFlags.Instance | BindingFlags.NonPublic);
                    return (fld.GetValue(entData) as DateTime?);
                }
                else {
                    return null;
                }
            }
            set
            {
                if (typeof(T).BaseType == typeof(BaseEntityData))
                {
                    OnPropertyChanging();
                    FieldInfo fld = typeof(T).GetField("_deletedDate", BindingFlags.Instance | BindingFlags.NonPublic);
                    fld.SetValue(entData, value);
                    OnPropertyChangedWidthStatus();

                }
                else {
                }
            }
        }
        /// <summary>
        /// In Base entity calss i couldn't know if generics T extends or less BaseEntityData, 
        /// so i provided the property that uses reflection to read the value of the lastModifiedByUser field if present, 
        /// otherwise it returns null
        /// </summary>
        public User lastModifiedByUser
        {
            get
            {
                if (typeof(T).BaseType == typeof(BaseEntityData))
                {
                    FieldInfo fld = typeof(T).GetField("_lastModifiedByUser", BindingFlags.Instance | BindingFlags.NonPublic);
                    return (User)fld.GetValue(entData);
                }
                else {
                    return null;
                }
            }
            set
            {
                if (typeof(T).BaseType == typeof(BaseEntityData))
                {
                    OnPropertyChanging();
                    FieldInfo fld = typeof(T).GetField("_lastModifiedByUser", BindingFlags.Instance | BindingFlags.NonPublic);
                    fld.SetValue(entData, value);
                    OnPropertyChangedWidthStatus();
                }
                else {
                }
            }
        }
        #endregion

        #region Bind dati di sistema
        /// <summary>
        /// Populates the standard fields for record system management: Start Date validity, validity End Date, LastModifiedBy, LastModifiedDate, deletedDate
        /// </summary>
        /// <param name="dr">The DataRow from which to read the values</param>
        /// <remarks></remarks>
        public void SetSystemData(DataRow dr)
        {
            SetSystemData(dr, "");
        }

        /// <summary>
        /// Populates the standard fields for record system management: Start Date validity, validity End Date, LastModifiedBy, LastModifiedDate, deletedDate. It adds to the standard name a suffix to manage queries that relate several times the same table
        /// It uses the BaseEntity interface characteristics to access to system value of generic type T
        /// </summary>
        /// <param name="dr">The DataRow from which to read the values</param>
        /// <param name="suffix">The suffix used in the query to distinguish the various relations to the same table</param>
        /// <remarks></remarks>
        public void SetSystemData(DataRow dr, string suffix)
        {
            try
            {
                if (typeof(T).BaseType == typeof(BaseEntityData))
                {
                    if ((Convert.IsDBNull(dr[TablePrefix + "_validityStartDate" + suffix])))
                    {
                    }
                    else {
                        this.validityStartDate = Convert.ToDateTime(dr[TablePrefix + "_validityStartDate" + suffix]);
                    }
                    if ((Convert.IsDBNull(dr[TablePrefix + "_validityEndDate" + suffix])))
                    {
                    }
                    else {
                        this.validityEndDate = Convert.ToDateTime(dr[TablePrefix + "_validityEndDate" + suffix]);
                    }
                    if ((Convert.IsDBNull(dr[TablePrefix + "_lastModifiedBy" + suffix])))
                    {
                    }
                    else {
                        this.lastModifiedBy = Convert.ToInt32(dr[TablePrefix + "_lastModifiedBy" + suffix]);
                    }
                    if ((Convert.IsDBNull(dr[TablePrefix + "_lastModifiedDate" + suffix])))
                    {
                    }
                    else {
                        this.lastModifiedDate = Convert.ToDateTime(dr[TablePrefix + "_lastModifiedDate" + suffix]);
                    }
                    if ((Convert.IsDBNull(dr[TablePrefix + "_deletedDate" + suffix])))
                    {
                    }
                    else {
                        this.deletedDate = Convert.ToDateTime(dr[TablePrefix + "_deletedDate" + suffix]);
                    }
                    if ((Convert.IsDBNull(dr[TablePrefix + "_USER_ID"])))
                    {
                    }
                    else {
                        User user = new User();
                        user.USER_ID_PK = Convert.ToInt32(dr[TablePrefix + "_USER_ID" + suffix]);
                        if ((!Convert.IsDBNull(dr[TablePrefix + "_USER_NAME" + suffix])))
                        {
                            user.USER_NAME = dr[TablePrefix + "_USER_NAME" + suffix].ToString();
                        }
                        if ((!Convert.IsDBNull(dr[TablePrefix + "_USER_PASSWORD" + suffix])))
                        {
                            user.USER_PASSWORD = dr[TablePrefix + "_USER_PASSWORD" + suffix].ToString();
                        }
                        if ((!Convert.IsDBNull(dr[TablePrefix + "_USER_SURNAME" + suffix])))
                        {
                            user.USER_SURNAME = dr[TablePrefix + "_USER_SURNAME" + suffix].ToString();
                        }
                        if ((!Convert.IsDBNull(dr[TablePrefix + "_USER_USERNAME" + suffix])))
                        {
                            user.USER_USERNAME = dr[TablePrefix + "_USER_USERNAME" + suffix].ToString();
                        }
                        this.lastModifiedByUser = user;
                    }
                }

            }
            catch (Exception ex)
            {
                throw ex;
            }
        }
        #endregion
        #region IEditable
        /// <summary>
        /// When a field of the entity changes value, if the entity is not in insert or delete state, the current state is set to edit
        /// </summary>
        /// <param name="caller">The name of the changed field</param>
        internal void OnPropertyChangedWidthStatus([CallerMemberName] string caller = null)
        {
            if (CurrentState != ObjectState.insert & CurrentState != ObjectState.delete)
            {
                CurrentState = ObjectState.edit;
            }
            OnPropertyChanged(caller);
        }

        /// <summary>
        /// Event handler for undo changes
        /// </summary>
        public void CancelEdit()
        {
            if (_inTxn)
            {
                this.entData = BackupData;
                //restore the backup
                _inTxn = false;
                CurrentState = ObjectState.view;
            }
        }

        /// <summary>
        /// Event handler for end of the changes
        /// </summary>
        public void EndEdit()
        {
            //If _inTxn Then
            //    BackupData = New T 'inizializza l'oggetto di backup
            //    '_inTxn = False
            //    'CurrentState = ObjectState.view
            //End If
        }

        /// <summary>
        /// Event handler for begin of the changes
        /// </summary>
        public void BeginEdit()
        {
            if (!_inTxn)
            {
                //creates a backup of the current object
                this.BackupData = (T)((ICloneable)entData).Clone();                
                _inTxn = true;
            }
        }
        #endregion
        #region IBaseEntity
        /// <summary>
        /// identification code of the table in the database. 4 uppercase characters
        /// </summary>
        /// <value></value>
        /// <returns></returns>
        /// <remarks></remarks>
        public string TablePrefix
        {
            get { return _tablePrefix; }
            set { _tablePrefix = value; }
        }

        /// <summary>
        /// In transaction data, not persisted
        /// </summary>
        /// <value></value>
        /// <returns></returns>
        /// <remarks></remarks>
        public bool inTxn
        {
            get { return _inTxn; }
            set { _inTxn = value; }
        }
        /// <summary>
        /// Current state of the entity
        /// </summary>
        public ObjectState CurrentState
        {
            get { return _currentState; }
            set { _currentState = value; }
        }

        public bool isValid()
        {
            return deletedDate != null;
        }

        /// <summary>
        /// It resets the state of the entity after database reading.
        /// The field are setted for the initialization not by a change, so the entity state must be reset to view
        /// </summary>
        /// <remarks></remarks>
        public void ResetTransactionState()
        {
            this.CurrentState = ObjectState.view;
            this.inTxn = false;
        }
        /// <summary>
        /// It copy the system value of this object in a new object to have a clone
        /// </summary>
        /// <param name="cloned">The cloned object</param>
        public void CloneSystemData(IBaseEntity cloned)
        {
            cloned.lastModifiedBy = this.lastModifiedBy;
            cloned.lastModifiedDate = this.lastModifiedDate;
            cloned.deletedDate = this.deletedDate;
            cloned.validityEndDate = this.validityEndDate;
            cloned.validityStartDate = this.validityStartDate;
            cloned.lastModifiedByUser = (this.lastModifiedByUser == null ? null : (User)this.lastModifiedByUser.Clone());
            cloned.CurrentState = this.CurrentState;
        }
        #endregion
    }
```