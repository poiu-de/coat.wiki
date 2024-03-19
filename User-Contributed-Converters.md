User-contributed Converters
===========================

Coat comes with a set of
[default converters](https://javadoc.io/doc/de.poiu.coat/coat-runtime/latest/de/poiu/coat/convert/converters/package-summary.html)
for different types.

Some specialized converters for other types that are no good candidates to
be included in Coats runtime package can be provided here.

Good converters are for types that are ideally immutable or at least
thread-safe. If that is not the case this should be explicitly mentioned.


MessageDigest
-------------

Coat versions up to release 1.0.1 included a converter for
[MessageDigest](https://docs.oracle.com/en%2Fjava%2Fjavase%2F11%2Fdocs%2Fapi%2F%2F/java.base/java/security/MessageDigest.html).
Unfortunately MessageDigest is a stateful object and therefore not
thread-safe. This is the reason it has been removed from the Coat runtime
package. But of course it can be used in projects where thread-safety
doesn’t matter or is explicitly handled by the application itself.

If necessary the Converter from the older Coat releases can be found
[here](https://github.com/poiu-de/coat/blob/coat-1.0.1/coat-runtime/src/main/java/de/poiu/coat/convert/MessageDigestConverter.java).


List<Integer>
-------------

Optional collections are not supported by Coat out of the box. If such
functionality is required a custom converter can be provided for the actual
collection. This is an example for a converter for lists of integers.

```java
package de.poiu.coat.example;

import de.poiu.coat.convert.converters.Converter;
import de.poiu.coat.convert.converters.IntegerConverter;
import de.poiu.coat.convert.TypeConversionException;
import java.util.ArrayList;
import java.util.List;


public class IntListConverter implements Converter<List<Integer>> {
  private final IntegerConverter ic= new IntegerConverter();

  @Override
  public List<Integer> convert(final String stringValue) throws TypeConversionException {
    final String[] splitString= stringValue.split("\\s+");
    final List<Integer> result= new ArrayList(splitString.length);
    for (final String s : splitString) {
      result.add(ic.convert(s));
    }

    return result;
  }
}
```
