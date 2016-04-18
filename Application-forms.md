The application is a Windows form type. It is a simple crud application so, many forms have design and functionality in common. I created two kind of base forms, one for the simplest module that manage single table data, and another for the forms that show a list of main entity and manage the detail for these entities and for related ones.

##frmBaseListDetail
This is the BaseListDetail form design:  

![BaseListDetail](https://github.com/cervelliriccardo/VetenaryExample/blob/master/Wiki_image/frmBaseListDetail.JPG)

And this is some code:  
```csharp
public partial class frmBaseListDetail : Form
    {
        #region LocalMembers
        //Enumerator for the current state of the operation
        internal ViewEditing oViewEditing = new ViewEditing();
        internal BindingSource mainBindingSource;
        internal event PropertyChangedEventHandler ViewEditingStatusChanged;
        internal event EventHandler ButtonReloadClicked;
        internal event EventHandler ButtonNewClicked;
        internal event EventHandler ButtonDeleteClicked;
        internal event EventHandler ButtonCancelClicked;
        internal event EventHandler ButtonRestoreClicked;
        internal event EventHandler ButtonSaveClicked;
        internal event EventHandler JustValidCheckedChanged;
        internal event PropertyChangedEventHandler CurrElPropertyChanged;
        internal object[] ControlsToCheck;
        internal IBaseEntity _CurrEl;
        public IBaseEntity CurrEl
        {
            get { return _CurrEl; }
            set
            {
                _CurrEl = value;
                if (_CurrEl != null)
                    _CurrEl.PropertyChanged += CurrentElement_PropertyChanged;
            }
        }
        #endregion
        #region Constructor
        public frmBaseListDetail()
        {
            InitializeComponent();
            oViewEditing.OnStatusChanged += oViewEditing_StatusChanged;
        }
        #endregion
        #region GUI
        /// <summary>
        /// Interface set by operation's state
        /// </summary>
        /// <remarks></remarks>
        internal void SetGui4UserProfile()
        {
            btnRestore.Enabled = CurrEl == null ? false : CurrEl.isValid();
            ckiJustValid.Enabled = oViewEditing.actualStatus == state.view;
        }
        /// <summary>
        /// Event handler for databinding current property change
        /// </summary>
        private void CurrentElement_PropertyChanged(object sender, PropertyChangedEventArgs e)
        {
            if (oViewEditing.actualStatus != state.insert)
            {
                oViewEditing.actualStatus = state.edit;
            }
            if (CurrElPropertyChanged != null)
            {
                CurrElPropertyChanged(sender, e);
            }
        }
        /// <summary>
        /// Raise event for operation status change
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void oViewEditing_StatusChanged(object sender, PropertyChangedEventArgs e)
        {
            if (ViewEditingStatusChanged != null)
            {
                ViewEditingStatusChanged(sender, e);
            }
        }
        #endregion
        #region Action
        private void btnPrevious_Click(object sender, EventArgs e)
        {
            panel1.Focus();
            ViewEditing.MoveTo(oViewEditing, mainBindingSource, (Button)sender, panel1);
        }
        private void btnReload_Click(Object sender, EventArgs e)
        {
            try
            {
                Display.ShowWaitCursor(this, true);
                panel1.Focus(); 

                if (oViewEditing.actualStatus != state.view)
                {
                    Display.ShowMessage((oViewEditing.actualStatus == state.edit ? "Editing" : "Inserting") +
                                            " in action!" +
                                            Environment.NewLine +
                                            "Save or Cancel before procede");
                }
                else {
                    if (ButtonReloadClicked != null)
                    {
                        ButtonReloadClicked(sender, e);
                    }
                }
            }
            catch (Exception ex)
            {
                Display.ShowError(ex.Message);
            }
            finally
            {
                Display.ShowWaitCursor(this, false);
            }
        }
        private void ckiJustValid_CheckedChanged(object sender, EventArgs e)
        {
            panel1.Focus();
            if (Display.CheckInEditMode(this, oViewEditing))
                return;
            if (JustValidCheckedChanged != null)
            {
                JustValidCheckedChanged(sender, e);
            }
        }
        #endregion
    }
```  

The customers form inherits from frmBaseListDetail and has this appearance:  

![CustomersForm](https://github.com/cervelliriccardo/VetenaryExample/blob/master/Wiki_image/frmCustomers.JPG)
![CustomersFormDetails](https://github.com/cervelliriccardo/VetenaryExample/blob/master/Wiki_image/frmCustomersDet.JPG)  

Here some code for customers form:  

```csharp
public partial class frmCustomers : VetExample.Base.frmBaseListDetail
    {
        #region LocalMembers
        CustomerBLL custBll = new CustomerBLL();

        public Customer CurrentElement
        {
            get { return (Customer)CurrEl; }
            set { CurrEl = value; }
        }
        #endregion
        #region GUI
        public frmCustomers()
        {
            try
            {
                Initialize();
            }
            catch (Exception ex)
            {
                Display.ShowError(ex.Message);
            }
        }
        private void Initialize()
        {
            this.InitializeComponent();
            this.mainBindingSource = customerBindingSource;
            //Controls initialization to validate on saving
            ControlsToCheck = new object[] {
                tbName,
                tbSurname
            };

            ViewEditingStatusChanged += onViewEditingStatusChanged;
            ButtonReloadClicked += onButtonReloadClicked;
            ButtonNewClicked += onButtonNewClicked;
            ButtonDeleteClicked += onButtonDeleteClicked;
            ButtonCancelClicked += onButtonCancelClicked;
            ButtonRestoreClicked += onButtonRestoreClicked;
            ButtonSaveClicked += onButtonSaveClicked;
            JustValidCheckedChanged += onJustValidCheckedChanged;
            CurrElPropertyChanged += onCurrElPropertyChanged;
            tcListDetail.SelectedIndexChanged += ChangeTabControlPage;
            dgvCustomers.CellFormatting += grid_CellFormatting;
            dgvAnimals.CellFormatting += grid_CellFormatting;
            dgvTreatments.CellFormatting += grid_CellFormatting;
        }       
        #endregion
        #region DataLoader
        private void RefreshCustomers(bool reload)
        {
            try
            {
                bool result = !reload;
                if (reload)
                {
                    result = custBll.GetAllCustomersFull(ckiJustValid.Checked);
                }
                if (result)
                {
                    if (custBll.customers != null)
                    {
                        customerBindingSource.DataSource = custBll.customers;
                        if (customerBindingSource.Current != null)
                            CurrentElement = (Customer)customerBindingSource.Current;

                        dgvCustomers.ReadOnly = true;
                        tsslFound.Text = custBll.customers.Count.ToString();
                        SetGui4UserProfile();
                    }
                }
            }
            .
            .
        }
        #endregion
        #region Action
        #region Customers
        private void onCurrElPropertyChanged(object sender, PropertyChangedEventArgs e)
        {

        }
        private void onJustValidCheckedChanged(object sender, EventArgs e)
        {
            RefreshCustomers(true);
        }
        private void onButtonSaveClicked(object sender, EventArgs e)
        {
            try
            {
                Display.ShowWaitCursor(this, true);
                bool retOp = false;

                if (oViewEditing.actualStatus == state.edit)
                {
                    retOp = custBll.UpdateFull(CurrentElement);
                }
                else if (oViewEditing.actualStatus == state.insert)
                {
                    retOp = custBll.SaveFull(CurrentElement);
                }
                if (retOp)
                {
                    oViewEditing.actualStatus = state.view;
                    ViewEditing.ResetErrorMessages(ControlsToCheck);
                    onButtonReloadClicked(sender, e);
                    Display.ShowMessage(Properties.Resources.ProperlySaved);
                }
                else {
                    Display.ShowError(Properties.Resources.SavingErrors);
                }
            .
            .
        }
        private void onButtonRestoreClicked(object sender, EventArgs e)
        {
            try
            {
                if (CurrentElement == null || CurrentElement.CUST_SURMANE == null)
                {
                    Display.ShowWarning(string.Format(Properties.Resources.MustSelectToRestore, "a customer"));
                    return;
                }
                if (Display.ShowMessageWithConferm(string.Format(Properties.Resources.SureToRestore, "the customer", CurrentElement.ToString()), Properties.Resources.WorningDataRestoring) == System.Windows.Forms.DialogResult.Yes)
                {
                    if (custBll.Restore(CurrentElement))
                    {
                        RefreshCustomers(true);
                        oViewEditing.actualStatus = state.view;
                        Display.ShowMessage(string.Format(Properties.Resources.SuccessfullyRestored, "Customer"));
                    }
                    else {
                        Display.ShowMessage(string.Format(Properties.Resources.WarningNotRestored, "customer"));
                    }
                }
            .
            .
        }
        private void onButtonCancelClicked(object sender, EventArgs e)
        {
            try
            {
                customerBindingSource.CancelEdit();
                RefreshCustomers(true);
                ViewEditing.ResetErrorMessages(ControlsToCheck);
                oViewEditing.actualStatus = state.view;
            .
            .
        }        
        private void onButtonNewClicked(object sender, EventArgs e)
        {
            SetDefaultNewValue();
        }
        private void onButtonReloadClicked(object sender, EventArgs e)
        {
            RefreshCustomers(true);
        }
        private void onViewEditingStatusChanged(object sender, PropertyChangedEventArgs e)
        {
            SetGui4UserProfile();
        }
        #endregion        
        #endregion
        #region Binding
        private void SetDefaultNewValue()
        {
            try
            {
                customerBindingSource.AddNew();
                tcListDetail.SelectedTab = tpDetails;
                tbName.Focus();
                oViewEditing.actualStatus = state.insert;
            }
            catch (Exception ex)
            {
                Display.ShowError(ex.Message);
            }
        }
        private void customerBindingSource_PositionChanged(object sender, EventArgs e)
        {
            try
            {
                CurrentElement = (Customer)customerBindingSource.Current;
                ViewEditing.ResetErrorMessages(ControlsToCheck);
                SetGui4UserProfile();
            }
            catch (Exception ex)
            {
                Display.ShowError(ex.Message);
            }
            finally
            {
                if (oViewEditing.actualStatus != state.insert)
                {
                    oViewEditing.actualStatus = state.view;
                }
            }
        }
        private void animalsBindingSource_AddingNew(object sender, AddingNewEventArgs e)
        {
            Animal newAnim = new Animal(true);
            newAnim.customer = new Customer(CurrentElement.CUST_ID_PK, false);
            e.NewObject = newAnim;
        }
        private void treatmentsBindingSource_AddingNew(object sender, AddingNewEventArgs e)
        {
            Treatment newTreat = new Treatment(true);
            Animal curAnimal = (Animal)animalsBindingSource.Current;
            newTreat.animal = new Animal(curAnimal.ANIM_ID_PK, curAnimal.ANIM_CUST_ID, false);
            e.NewObject = newTreat;
        }
        #endregion        
```  

##frmBaseSimpleEdit
This is the frmBaseSimpleEdit form design:  

![BaseSimpleEdit](https://github.com/cervelliriccardo/VetenaryExample/blob/master/Wiki_image/frmBaseSimpleEdit.JPG)

And this is some code:  
```csharp
public partial class frmBaseSimpleEdit : Form
    {
        #region LocalMembers
        internal IBaseEntity CurrEl;
        internal object[] ControlsToCheck;
        public EventHandler SaveButtonClicked;
        public EventHandler CancelButtonClicked;
        #endregion
        #region action
        public frmBaseSimpleEdit()
        {
            InitializeComponent();
        }

        private void btnSave_Click(object sender, EventArgs e)
        {
            if (!ViewEditing.CheckMandatoryField(ref ControlsToCheck))
            {
                Display.ShowError("Check the highlighted fields");
                return;
            }
            try
            {
                Display.ShowWaitCursor(this, true);
                this.Focus();
                if (CurrEl.CurrentState != ObjectState.view)
                {
                    if (SaveButtonClicked != null)
                    {
                        SaveButtonClicked(sender, e);
                    }
                }
                else {
                    Display.ShowWarning("No changes to save");
                }
            }
            catch (Exception ex)
            {
                Display.ShowError(ex.Message);
            }
            finally
            {
                Display.ShowWaitCursor(this, false);
            }
        }
        private void btnCancel_Click(object sender, EventArgs e)
        {
            try
            {
                Display.ShowWaitCursor(this, true);
                this.Focus();
                
                if (CancelButtonClicked != null)
                {
                    CancelButtonClicked(sender, e);
                }
            }
            catch (Exception ex)
            {
                Display.ShowError(ex.Message);
            }
            finally
            {
                Display.ShowWaitCursor(this, false);
            }
        }
        #endregion        
    }
```  

The frmAnimal form inherits from frmBaseSimpleEdit and has this appearance:  

![AnimalForm](https://github.com/cervelliriccardo/VetenaryExample/blob/master/Wiki_image/frmAnimal.JPG)  

Here some code for customers form:  
```csharp
public partial class frmAnimal : VetExample.Base.frmBaseSimpleEdit
    {
        #region LocalMembers
        public Animal CurrentElement
        {
            get { return (Animal)CurrEl; }
            set
            {
                CurrEl = value;
                animalBindingSource.DataSource = value;
            }
        }
        #endregion
        #region Gui
        public frmAnimal()
        {
            Initialize();
        }
        private void Initialize()
        {
            this.InitializeComponent();

            ControlsToCheck = new object[]{
                    tbAnimalName,
                    cbAnimalType
                };
            CancelButtonClicked += onCancelButtonClicked;
            SaveButtonClicked += onSaveButtonClicked;
            LoadAnimalType();
        }      
        #endregion
        #region DataLoader
        private void LoadAnimalType()
        {
            try
            {
                AnimalTypeBLL animTypeBll = new AnimalTypeBLL();
                bool result = animTypeBll.GetAnimalType();
                if (result)
                {
                    animalTypeBindingSource.DataSource = animTypeBll.animalTypes;
                    cbAnimalType.Refresh();
                }
            }
            catch (Exception ex)
            {
                Display.ShowError(ex.Message);
            }
        }
        #endregion
        #region Action
        private void onSaveButtonClicked(object sender, EventArgs e)
        {
            DialogResult = DialogResult.OK;
            Close();
        }
        private void onCancelButtonClicked(object sender, EventArgs e)
        {
            if (CurrentElement.CurrentState != ObjectState.view)
            {
                if (Display.ShowMessageWithConferm("Cancel operation?", "CANCEL") == DialogResult.Yes)
                {
                    this.DialogResult = DialogResult.Abort;
                    this.Close();
                }
            }
            else {
                this.DialogResult = DialogResult.Cancel;
                this.Close();
            }
        }
        #endregion        
    }
```