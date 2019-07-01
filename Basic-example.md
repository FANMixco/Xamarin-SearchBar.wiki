# XML

The first part is to add your new control to your XML:

    <tk.supernovaic.MaterialSearchBar.MaterialSearchBar
        style="@style/MaterialSearchBarLight"
        app:mt_speechMode="true"
        app:mt_hint="Custom hint"
        app:mt_maxSuggestionsCount="10"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:id="@+id/searchBar" />
# C#

The next part is to add it to your **Activity**:

    public partial class YourClassActivity : AppCompatActivity, NavigationView.IOnNavigationItemSelectedListener, MaterialSearchBar.IOnSearchActionListener
    {    
        private MaterialSearchBar MSearchBar { get; set; }

        protected override void OnCreate(Bundle savedInstanceState)
        {
            base.OnCreate(savedInstanceState);

            MSearchBar = FindViewById<MaterialSearchBar>(Resource.Id.searchBar);

            MSearchBar.SetOnSearchActionListener(this);

            MSearchBar.AddTextChangeListener(new MaterialSearchBarListener());
        }

        void MaterialSearchBar.IOnSearchActionListener.OnButtonClicked(int p0)
        {
            switch (p0)
            {
                case MaterialSearchBar.ButtonNavigation:
                    Drawer.OpenDrawer((int)GravityFlags.Left);
                    break;
                case MaterialSearchBar.ButtonSpeech:
                    break;
                case MaterialSearchBar.ButtonBack:
                    MSearchBar.DisableSearch();
                    break;
            }
        }
    }


Also, it's important to implement the **Listener** to know when there is any change in the Input.


    public partial class YourClassActivity
    {
        private class MaterialSearchBarListener : Java.Lang.Object, ITextWatcher
        {
            public void AfterTextChanged(IEditable s)
            {

            }

            public void BeforeTextChanged(ICharSequence s, int start, int count, int after)
            {

            }

            public void OnTextChanged(ICharSequence s, int start, int before, int count)
            {

            }
        }
    }