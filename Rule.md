* [NotNullRule]
* [EmailRule]
* [RegexpRule]
* [TextLengthRule]
* [TextNotEmptyRule]
* [ConfirmPasswordRule] (for pair)

## How to create a custom rule

```java
public class CustomViewRule extends AbstractRule<String> {

    protected CustomViewRule(String errorMessage) {
        super(errorMessage);
    }

    @Override
    public boolean verify(String value) {
        return false;
    }
}
```

[NotNullRule]: https://github.com/pavel163/Inspector/blob/master/library/src/main/java/com/ebr163/inspector/rule/NotNullRule.java
[EmailRule]: https://github.com/pavel163/Inspector/blob/master/library/src/main/java/com/ebr163/inspector/rule/EmailRule.java
[RegexpRule]: https://github.com/pavel163/Inspector/blob/master/library/src/main/java/com/ebr163/inspector/rule/RegexpRule.java
[TextLengthRule]: https://github.com/pavel163/Inspector/blob/master/library/src/main/java/com/ebr163/inspector/rule/TextLengthRule.java
[TextNotEmptyRule]: https://github.com/pavel163/Inspector/blob/master/library/src/main/java/com/ebr163/inspector/rule/TextNotEmptyRule.java
[ConfirmPasswordRule]: https://github.com/pavel163/Inspector/blob/master/library/src/main/java/com/ebr163/inspector/rule/pair/ConfirmPasswordRule.java