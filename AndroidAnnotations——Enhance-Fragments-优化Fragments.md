AndroidAnnotations——Enhance Fragments 优化Fragments
---------------------------------------------------

---
Enhanced Fragments 优化Fragments

To start using AndroidAnnotations features in a fragment, annotate it with `@EFragment:`
在fragment中使用AndroidAnnotations需要给它加`@EFragment`注解：
```java
@EFragment
public class MyFragment extends Fragment {

}
```
----------
AndroidAnnotations will generate a fragment subclass with a trailing underscore, e.g.MyFragment_. You should use the generated subclass in your xml layouts and when creating new instance fragments:AndroidAnnotations将生成一个尾部带下划线的fragment子类，比如MyFragment_。你需要在布局xml文件和创建实例的时候使用生成的子类：
```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="fill_parent"
    android:layout_height="fill_parent"
    android:orientation="horizontal" >

    <fragment
        android:id="@+id/myFragment"
        android:name="com.company.MyFragment_"
        android:layout_width="fill_parent"
        android:layout_height="fill_parent" />

</LinearLayout>
```
----------
Programmatically:代码方式：
```java
MyFragment fragment = new MyFragment_();
```
You can now use all kind of annotations in your fragment:
现在你可以在你的fragment中使用全部的注解：
```java
@EFragment
public class MyFragment extends Fragment {
        @Bean
        SomeBean someBean;
        
        @ViewById
        TextView myTextView;

        @App
        MyApplication customApplication;
        
        @SystemService
        ActivityManager activityManager;
        
        @Click
        void myButton() {
        }

        @UiThread
        void uiThread() {

        }

        @AfterInject
        void calledAfterInjection() {
        }
        
        @AfterViews
        void calledAfterViewInjection() {
        }
}
```

Fragment Layout Fragment布局
--------------------------

The standard way to associate a view with a fragment is to override `onCreateView()`:
结合view和fragment的标准方法是重`写onCreateView()`函数：
```java
@EFragment
public class MyFragment extends Fragment {
    public View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState) {
        View view = inflater.inflate(R.layout.my_fragment_layout, container, false);
        return view;
    }
}
```
You can let AndroidAnnotations handle that for you by setting the value param of the`@EFragment` annotation:你可以让AndroidAnnotations为你处理这种情况，它会设置`@EFragment` 注解的 value 参数：
```java
@EFragment(R.layout.my_fragment_layout)
public class MyFragment extends Fragment {
}
```
If you need to override `onCreateView()`, e.g. because you need to access savedInstanceState, you can still let AndroidAnnotations handle the layout creation by returning null:如果你需要重写`onCreateView()`函数，可能因为你要使用 savedInstanceState，你仍然可以让AndroidAnnotations 通过返回 null来处理这个布局的创建：
```java
@EFragment(R.layout.my_fragment_layout)
public class MyFragment extends Fragment {
    public View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState) {
        return null;
    }
}
```

Injecting Fragments 注入Fragments
-------------------------------

You may inject fragments in classes annotated with @EActivity, `@EFragment,@EView,@EViewGroup, @EBean, using @FragmentById or @FragmentByTag`. If you don't specify any value on the annotation, the field name is used.
你可能通过使用 `@FragmentById` 或者`@FragmentByTag`将fragment注入到加了 `@EActivity, @EFragment, @EView,@EViewGroup,@EBean`
注解的类中。假如你没有指定任何值在注解上，将会使用默认字段名。

We recommend using `@FragmentById` rather then `@FragmentByTag`, because no compile time validation is performed for the latter.
相对于`@FragmentByTag`  ，我们更推荐使用 `@FragmentById`，因为后者不会执行编译时验证


----------
Please be aware that `@FragmentById` and `@FragmentByTag` can only inject fragments, not create them, so they must already exist in the activity (either by defining them in the layout or by creating them programmatically in `onCreate()`.
请注意， `@FragmentById` 和 `@FragmentByTag` 只能注入到fragment中，而不能创建它们，所以它们在activity中必须已经存在（不论是在布局中定义或者在 `onCreate()`代码中创建。

You can inject fragments even if they are not annotated with `@EFragment`.
你可以注入fragment即使它们没有使用 `@EFragment`注解。
```java
@EActivity(R.layout.fragments)
public class MyFragmentActivity extends FragmentActivity {
  @FragmentById
  MyFragment myFragment;
        
  @FragmentById(R.id.myFragment)
  MyFragment myFragment2;
        
  @FragmentByTag
  MyFragment myFragmentTag;
        
  @FragmentByTag("myFragmentTag")
  MyFragment myFragmentTag2;
}
```
