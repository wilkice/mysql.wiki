# [Datatype](https://dev.mysql.com/doc/refman/8.0/en/data-types.html)
## Numeric
### Syntax
- the `int(M)` M stands for display width, is unrelated to range of value it can store. (Deprecated since v8.0.17)
- `M` for floating number or decimal stands for all numbers it can hold
-  signed by default, `UNSIGNED` for float, decimal, double is deprecated since v8.0.17
-  SERIAL is ` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT UNIQUE`
-  **substration of unsigned value is unsigned**, pay atten to this

### Bit(not consider now)
### int
-  Bool is an alias of `TINYINT()`
-  TINYINT: 0-255, -128 ~ 127
-  SMALLINT: 65535
-  MEDIUMINT: 0 ~ 1677 7215
-  INT: 0 ~ 42 9496 7295
-  BIGINT: 0 ~  18446744073709551615
-  pay attention to data flow when doing math on `BIGINT`
- `auto increment`, if `not null`, `null` and `0` will still get the next value. if auto set auto increment value to a bigger value, the sequence value will be the bigger value. But you can still specify value in the blank range, the next value for not specify will still be bigger value's next value.
  ```sql
  create table stu (id serial, age tinyint unsigned not null);
  insert into stu values (0, 12);  # 1, 12
  insert into stu (age) values (45);  # 2, 45
  insert into stu (id, age) values (45,89);  # 45, 89
  insert into stu (age) values (12);  # 46, 12
  insert into stu (id, age) values (3, 12);  # 3, 12
  insert into stu (age) values (46);  # 47, 46
  ```
### Decimal
- Decimal(M, D), M stands for all numbers, D stands for number after decimal point, M default to 10,  D default to 0. Decimal(3,2) ranges from -9.99 to 9.99
- mysql store `decimal` value in binary format
- also need to pay attention to data flow
### Float and Double(not consider now)

## String
## Date and Time
## Spatial(not consider now)
## Json(not consider now)