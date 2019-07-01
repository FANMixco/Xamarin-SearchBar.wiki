![](https://github.com/mancj/MaterialSearchBar/raw/master/art/pv3.png)

## Prerequisites:

[Basic implementation tutorial](https://github.com/FANMixco/Xamarin-SearchBar/wiki/Basic-implementation)

***

## Step 1. Define your data model.

	public class Product
	{
		public string Title { get; set; }
		public string SubTitle { get; set; }

		public Product(string title, string subTitle)
		{
			Title = title;
			SubTitle = subTitle;
		}
	}

***

## Step 2. Create a ViewHolder.

This class inherits from the **RecyclerView.ViewHolder**. The ViewHolder will perform the same functions as in RecyclerView. If you have some doubts about it, you can check it [here](https://developer.android.com/reference/android/support/v7/widget/RecyclerView.ViewHolder.html).

    public class SuggestionHolder : RecyclerView.ViewHolder
    {
        public TextView Title { get; set; }
        public TextView Subtitle { get; set; }
        public ImageView ImgThumbnail { get; set; }

        public SuggestionHolder(View itemView) : base(itemView)
        {
            Title = itemView.FindViewById<TextView>(Resource.Id.title);
            Subtitle = itemView.FindViewById<TextView>(Resource.Id.subtitle);
            ImgThumbnail = itemView.FindViewById<ImageView>(Resource.Id.imgThumbnail);
        }
    }

***

## Step 3. Create an XML Template.

	<?xml version="1.0" encoding="utf-8"?>
	<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
		xmlns:app="http://schemas.android.com/apk/res-auto"
		android:orientation="horizontal" android:layout_width="match_parent"
		android:padding="16dp"
		android:layout_height="80dp"
		android:background="?attr/selectableItemBackground"
		android:clickable="true">

		<ImageView
			android:layout_width="wrap_content"
			android:layout_height="wrap_content"
			app:srcCompat="@drawable/basket"
			android:id="@+id/imageView2" />

		<LinearLayout
			android:orientation="vertical"
			android:layout_width="match_parent"
			android:layout_height="match_parent"
			android:layout_marginLeft="16dp">

			<TextView
				android:text="TextView"
				android:layout_width="match_parent"
				android:layout_height="wrap_content"
				android:id="@+id/title"
				android:textAppearance="@style/TextAppearance.AppCompat.Medium"
				android:textColor="@android:color/black"
				android:textStyle="normal|bold" />

			<TextView
				android:text="TextView"
				android:layout_width="match_parent"
				android:layout_height="wrap_content"
				android:id="@+id/subtitle"
				android:layout_marginTop="4dp" />
		</LinearLayout>

	</LinearLayout>

***

## Step 4. Create an Adapter

This adapter is going to inherit from the **SuggestionsAdapter** and it possess some methods to override:

* GetSingleViewHeight()
* OnCreateViewHolder(...)
* OnBindSuggestionHolder(...)

And other public methods, such as:

* AddSuggestion(string r)
* SetSuggestions(List<string> suggestions)
* ClearSuggestions()
* DeleteSuggestion(int position, string r)

This is an example of the class to implement:

	public partial class CustomSuggestionsAdapter : SuggestionsAdapter
	{
		public override int GetSingleViewHeight()
		{
			return 0;
		}

		public override void OnBindSuggestionHolder(string suggestion, RecyclerView.ViewHolder holder, int position)
		{

		}

		public override RecyclerView.ViewHolder OnCreateViewHolder(ViewGroup parent, int viewType)
		{
			return null;
		}
	}

Now, you need to define the following actions:
**1. Define two static lists** for representing the **Suggestions** and **Suggestions_clone** objects from the SuggestionsAdapter. Also, a **copy** of your **Data Model**.

For example:

	private static List<string> Suggestions_Reader;
	private static List<string> Suggestions_Clone_Reader;
	private Products Products_Clone { get; set; }

They can be reassigned as follow:

	public void UpdateSuggestions(Products products)
	{
		Suggestions_Reader = Suggestions;
		Suggestions_Clone_Reader = Suggestions_clone;
		Products_Clone = products;
	}

This must be triggered after the **SuggestionsAdapter** has been **initialized**.

**2. Define an Inflater**.

For example:

	private readonly LayoutInflater Inflater;

	public CustomSuggestionsAdapter(LayoutInflater inflater) : base(inflater)
	{
		Inflater = inflater;
	}

**3. OnCreateViewHolder** - in this method you need to create and return an instance of your SuggestionHolder.

For example:

	public override RecyclerView.ViewHolder OnCreateViewHolder(ViewGroup parent, int viewType)
	{
		var view = Inflater.Inflate(Resource.Layout.item_custom_suggestion, parent, false);
		return new SuggestionHolder(view);
	}

**4. OnBindSuggestionHolder** - this method is used to get the data and from the suggestions and bind them to the SuggestionsHolder. Also, you need to cast your ViewHolder to your type.

For example:

	public override void OnBindSuggestionHolder(string suggestion, RecyclerView.ViewHolder holder, int position)
	{
		var sH = holder as SuggestionHolder;
		
		var currentProduct = Products.First(x => x.Title == suggestion);

		sH.Title.Text = currentProduct.Title;
		sH.SubTitle.Text = currentProduct.SubTitle;
	}

5. 

## Step 4. 