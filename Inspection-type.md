* [InspectionView] - for checking a view.
* [InspectionVariable] - for check a variable.
* [InspectionPair] - to check two objects that depend on each other

**InspectionView**

To create an `InspectionView`, use [InspectViewBuilder]
```java
Inspection<String> inspectionView = new InspectViewBuilder<EditText, String>(new EditText(this))
                .addRule(new TextNotEmptyRule("text is empty"))
                .addValueListener(new InspectionView.OnValueListener<EditText, String>() {
                    @Override
                    public String getValue(EditText view) {
                        return view.getText().toString();
                    }
                })
                .addErrorListener(new InspectionView.OnErrorListener<EditText>() {
                    @Override
                    public void setErrorEnabled(EditText view, String error, boolean enabled) {
                        //do something
                    }
                })
                .build();
```
For `TextInputLayout` there is a [TextInputLayoutInspectViewBuilder]:
```java
Inspection<String> inspectionView2 = new TextInputLayoutInspectViewBuilder(textInputLayoutView)
               .addRule(new TextNotEmptyRule("error message"))
               .build();
```

**InspectionVariable**

To create an `InspectionVariable`, use [InspectVariableBuilder]
```java
Inspection<String> inspectionVariable = new InspectVariableBuilder<>(variable)
                .addRule(new TextNotEmptyRule("error"))
                .addErrorListener(new InspectionVariable.OnErrorListener() {
                    @Override
                    public void setErrorEnabled(boolean enabled, String error) {
                        //do something
                    }
                })
                .build();
```

  [InspectionView]: https://github.com/pavel163/Inspector/blob/master/library/src/main/java/com/ebr163/inspector/view/InspectionView.java
  [InspectionVariable]: https://github.com/pavel163/Inspector/blob/master/library/src/main/java/com/ebr163/inspector/variable/InspectionVariable.java
  [InspectionPair]: https://github.com/pavel163/Inspector/blob/master/library/src/main/java/com/ebr163/inspector/pair/InspectionPair.java
  [InspectViewBuilder]: https://github.com/pavel163/Inspector/blob/master/library/src/main/java/com/ebr163/inspector/view/InspectViewBuilder.java
  [TextInputLayoutInspectViewBuilder]: https://github.com/pavel163/Inspector/blob/master/library/src/main/java/com/ebr163/inspector/view/TextInputLayoutInspectViewBuilder.java
  [InspectVariableBuilder]: https://github.com/pavel163/Inspector/blob/master/library/src/main/java/com/ebr163/inspector/variable/InspectVariableBuilder.java