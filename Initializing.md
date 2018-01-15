**Activity**

```java
public class MainActivity extends Activity {

    private Inspector inspector;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        inspector = new Inspector();
    }

    @Override
    protected void onDestroy() {
        inspector.clear();
        super.onDestroy();
    }
}
```
If you use AppCompat library:
```java
public class MainActivity extends AppCompatActivity {

    private Inspector inspector;
    
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        inspector = new Inspector(getLifecycle());
    }
}
```
**Fragment**
```java
public class ExampleFragment extends Fragment {

    private Inspector inspector;

    @Override
    public void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        inspector = new Inspector();
    }

    //code..

    @Override
    public void onDestroyView() {
        inspector.clear();
        super.onDestroyView();
    }
}
```
