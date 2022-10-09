## Format with I18nImpl

```java
public class Test implements I18nImpl {

    //<local!en_US:data.sample>
    public String format(String input) {
        return getFormat(FormatType.CLEAN).pattern(input).format();
    }

    /*
        * en_US will replaced with the language of the entity
    */

    public String format(String input, UUID entityId) {
        return getFormat(FormatType.CLEAN).pattern(input).entity(entityId).format();
    }

    //<local!en_US:data.sample!entityId>
    public String format(String input) {
        return getFormat(FormatType.CLEAN).pattern(input).format();
    }
}
```