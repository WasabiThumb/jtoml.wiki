# Primitives
A ``TomlPrimitive`` is defined as a scalar TOML value;
any value that is **not** an array or table.
- [String](https://toml.io/en/v1.0.0#string)
- [Integer](https://toml.io/en/v1.0.0#integer)
- [Float](https://toml.io/en/v1.0.0#float)
- [Boolean](https://toml.io/en/v1.0.0#boolean)
- [Offset Date-Time](https://toml.io/en/v1.0.0#offset-date-time)
- [Local Date-Time](https://toml.io/en/v1.0.0#local-date-time)
- [Local Date](https://toml.io/en/v1.0.0#local-date)
- [Local Time](https://toml.io/en/v1.0.0#local-time)

To inspect the actual type of a primitive as a ``TomlPrimitiveType`` enum value, use ``#type()``.

To retrieve the raw value of a primitive, use ``#value()``
(may be boxed, then upcast to ``Serializable``).

To create a new primitive, use the appropriate ``#of`` static
factory method; for instance ``#of(long)`` or ``#of(String)``.

---

## STRING
|                 Toml Type                  | Java Type  |  Type Checker   | Getter / Coercer |
|:------------------------------------------:|:----------:|:---------------:|:----------------:|
| [String](https://toml.io/en/v1.0.0#string) | ``String`` | ``#isString()`` | ``#asString()``  |

All non-string values are coercible to String, reporting the
form that the value serializes to.

---

## INTEGER
|                  Toml Type                   | Java Type |   Type Checker   | Getter / Coercer |
|:--------------------------------------------:|:---------:|:----------------:|:----------------:|
| [Integer](https://toml.io/en/v1.0.0#integer) | ``long``  | ``#isInteger()`` |  ``#asLong()``   |

Despite being named "Integer", the Java type of an Integer
value is ``long`` in order to support 64-bit values. The
``#asInteger()`` utility method is also provided, which
wraps ``#asLong()`` to return ``int`` and throws
``ArithmeticException`` if this would cause an overflow.

All non-integer values are coercible to Integer.
Failure to coerce a String value will raise
``NumberFormatException``.

---

## FLOAT
|                Toml Type                 | Java Type  |  Type Checker  | Getter / Coercer |
|:----------------------------------------:|:----------:|:--------------:|:----------------:|
| [Float](https://toml.io/en/v1.0.0#float) | ``double`` | ``#isFloat()`` | ``#asDouble()``  |

Despite being named "Float", the Java type of a Float
value is ``double`` in order to support double precision
values. The ``#asFloat()`` utility method is also provided, which wraps ``#asDouble()`` to return ``float`` and
truncates any extra precision.

All non-float values except date/times are coercible to Float.

---

## BOOLEAN
|                  Toml Type                   |  Java Type  |   Type Checker   | Getter / Coercer |
|:--------------------------------------------:|:-----------:|:----------------:|:----------------:|
| [Boolean](https://toml.io/en/v1.0.0#boolean) | ``boolean`` | ``#isBoolean()`` | ``#asBoolean()`` |

All non-boolean values are coercible to Boolean.

---

## OFFSET_DATE_TIME
|                           Toml Type                            |                                           Java Type                                            |      Type Checker       |    Getter / Coercer     |
|:--------------------------------------------------------------:|:----------------------------------------------------------------------------------------------:|:-----------------------:|:-----------------------:|
| [Offset Date-Time](https://toml.io/en/v1.0.0#offset-date-time) | [``OffsetDateTime``](https://docs.oracle.com/javase/8/docs/api/java/time/OffsetDateTime.html)† | ``#isOffsetDateTime()`` | ``#asOffsetDateTime()`` |

``#asDate()``/``#asInstant()`` are also provided, wrapping
``#asOffsetDateTime()``.

Only integer and other temporal values are coercible to
Offset Date-Time.

---

## LOCAL_DATE_TIME
|                          Toml Type                           |                                          Java Type                                           |      Type Checker      |    Getter / Coercer    |
|:------------------------------------------------------------:|:--------------------------------------------------------------------------------------------:|:----------------------:|:----------------------:|
| [Local Date-Time](https://toml.io/en/v1.0.0#local-date-time) | [``LocalDateTime``](https://docs.oracle.com/javase/8/docs/api/java/time/LocalDateTime.html)† | ``#isLocalDateTime()`` | ``#asLocalDateTime()`` |

Only integer and other temporal values are coercible to
Local Date-Time.

---

## LOCAL_DATE
|                          Toml Type                           |                                          Java Type                                           |      Type Checker      |    Getter / Coercer    |
|:------------------------------------------------------------:|:--------------------------------------------------------------------------------------------:|:----------------------:|:----------------------:|
| [Local Date](https://toml.io/en/v1.0.0#local-date) | [``LocalDate``](https://docs.oracle.com/javase/8/docs/api/java/time/LocalDate.html)† | ``#isLocalDate()`` | ``#asLocalDate()`` |

Only integer and other temporal values are coercible to
Local Date.

---

## LOCAL_TIME
|                     Toml Type                      |                                      Java Type                                       |    Type Checker    |  Getter / Coercer  |
|:--------------------------------------------------:|:------------------------------------------------------------------------------------:|:------------------:|:------------------:|
| [Local Time](https://toml.io/en/v1.0.0#local-time) | [``LocalTime``](https://docs.oracle.com/javase/8/docs/api/java/time/LocalTime.html)† | ``#isLocalTime()`` | ``#asLocalTime()`` |

Only integer and other temporal values are coercible to
Local Time.

---

† ``java.time`` structures are utilized for convenience,
however they are not entirely faithful to the TOML
specification. For instance, Java allows years outside
of the range 0 - 9999, which TOML does not permit. In this
case, an error is thrown. Java also supports up to
nanosecond precision on time types,
however the TOML specification only requires millisecond
precision. In this case, stable truncation occurs.
