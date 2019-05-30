## First Step: Requirements for using richcycler

* Item class that you list in recycler. [Example: User.java](https://github.com/nihatalim/richcycler/blob/master/app/src/main/java/tr/com/nihatalim/richcyclerview/models/User.java)
* Holder class that hold your holder layout elements. [Example: UserHolder.java](https://github.com/nihatalim/richcycler/blob/master/app/src/main/java/tr/com/nihatalim/richcyclerview/views/UserHolder.java)
* Holder layout file how to show your items. [Example: holder_user.xml](https://github.com/nihatalim/richcycler/blob/master/app/src/main/res/layout/holder_user.xml)

## a) Define on layout file like this:

```
<tr.com.nihatalim.richcycler.views.Richcycler
        android:id="@+id/richcycler"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        app:holder="@layout/holder_user"
        />
```

**_app:holder_** is your recyclerview holder layout.

## b) Define Richcycler instance on the class level in class file of defined layout:

```
private Richcycler<UserHolder, User> richcycler;
```

**_UserHolder_** is a holder type.

**_User_** is a model type.

## c) Inflate from layout file:
```
this.richcycler = findViewById(R.id.richcycler);
```

## d) Set OnAdapter interface to generic adapter inside of richcycler:
```
this.richcycler.adapter.setOnAdapter(new OnAdapter<UserHolder>() {
    @Override
    public UserHolder onCreate(ViewGroup parent, int viewType, View view) {
        return new UserHolder(view);
    }

    @Override
    public void OnBind(UserHolder userHolder, int position) {
        userHolder.tvUserHolder.setText(richcycler.adapter.getObjectList().get(position).name);
    }

    @Override
    public RecyclerView.LayoutManager setLayoutManager(RecyclerView.LayoutManager layoutManager) {
        ((LinearLayoutManager) layoutManager).setOrientation(LinearLayoutManager.VERTICAL);
        return layoutManager;
    }
});
```

## e) Set item list if you want:
```
this.richcycler.adapter.setObjectList(fetchUsers());
```

**_fetchUsers()_** is a function that returns list of User object.

## f) Final Step: Build richcycler:
```
this.richcycler.build();
```