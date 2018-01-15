The Inspector.inspect () call performs checks and can return the result via the appropriate callbacks in the `OnInspectListener`.

```java
inspector.setInspectListener(new Inspector.OnInspectListener() {
            @Override
            public void onInspect(boolean isValid, Map<String, Object> values) {
                //do something
            }
        });
```

`values` - inspections values. If you want to get values ​​in the `onInspect()` method, you need to call the `addInspection()` method with the key.