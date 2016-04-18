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
        private void btnFirst_Click(object sender, EventArgs e)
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
        private void btnDelete_Click(object sender, EventArgs e)
        {
            try
            {
                panel1.Focus();
                Display.ShowWaitCursor(this, true);
                if (Display.CheckInEditMode(this, oViewEditing))
                    return;
                if (ButtonDeleteClicked != null)
                {
                    ButtonDeleteClicked(sender, e);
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