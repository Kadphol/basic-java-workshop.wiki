## Large Class

 คือ class ที่ประกอบไปด้วยหลากหลาย method หรือมีความยาวมากๆ หรือสามารถสรุปสั้นได้ว่า class เดียวที่ทำได้ทุกอย่าง

## ต้นเหตุของปัญหา
โดยเริ่มต้น class มักจะมีขนาดเล็ก เมื่อเวลาผ่านไปเมื่อต้องการเพิ่ม feature ใหม่ ๆ เข้ามา programmer มักจะเพิ่มโค้ดหรือ method ลงใน class เดิมแทนที่จะเพิ่ม class ใหม่สำหรับ feature นั้น ๆ 

## วิธีการแก้ปํญหา
วิธีแก้สำหรับ class ที่มี function หลากหลายหน้าที่มากเกินไปก็คือแบ่ง class ออกไปโดยแบ่งออกเป็น

**1. Extract Class** สามารถช่วยได้เมื่อ behavior ใน class ที่มีขนาดใหญ่สามารถแยกได้ออกมาเป็น class ใหม่

**ตัวอย่าง**
```java
public class Customer {
    public int ID;
    public String firstName;
    public String LastName;
    public String address; // address นั้นเยอะมาก สามารถแยกออกมาเป็น class ใหม่ได้
    public String city;
    public int postcode;
    public String country;
    //...
}
```
**หลังจากทำการ Extract class**

```java
public class Customer {
    public int ID;
    public String firstName;
    public String LastName;
    public Address address;
    //...
}

public class Address {
    public int postcode;
    public String city;
    public String country;
    public String street;
    //...
}
```

**2. Extract Subclass** สามารถช่วยได้เมื่อ behavior ใน class ที่มีขนาดใหญ่สามารถที่จะ implement ด้วยวิธีอื่นหรือใช้ในกรณีเฉพาะ

**ตัวอย่าง**
```java
public class Person {
    private String name;
    private String jobTitle; // rare case
}
```
**หลังจากการ extract subclass**
```java
public class Person {
    protected String name;
}
public class Employee extends Person {
    private String jobTitle;
}
```

**3. Extract Interface** สามารถช่วยได้เมื่อจำเป็นต้องมี list ของ operation และ behavior ตามความต้องการของผู้ใช้งาน

**ตัวอย่าง**
```java
public class FizzRule {
    public boolean isRule() {//...} // Same method
    public String getResult() {//...}
}

public class BuzzRule {
    public boolean isRule() {//...} // Same method
    public String getResult() {//...}
}
```

**หลังจาก Extract interface**

interface
```java
public interface Rule {
    public boolean isRule() {//...}
    public String getResult() {//...}
}
```
class
```java
public class FizzRule implements Rule {
    // same code
}

public class BuzzRule implements Rule {
    // same code
}
```

ถ้า Class ที่มีขนาดใหญ่นั้นมีส่วนเกี่ยวข้องกับหน้าต่างกราฟิก คุณต้องลองย้ายบางข้อมูลและ behavior ไปยัง domain อื่น ซึ่งอาจจะจำเป็นต้องเก็บข้อมูลซ้ำซ้อนและต้องเก็บข้อมูลให้สอดคล้องกัน ซึ่งสามารถใช้วิธีการ [Duplicate Observed Data](https://sourcemaking.com/refactoring/duplicate-observed-data)


**ข้อดีหลังจากการ Refactor**
* การแยก large class ออกมาช่วยให้เราไม่ต้องจำ attribute จำนวนมากใน class
* การแยก large class ออกมาเป็น class ย่อย ๆ ช่วยลดความซ้ำซ้อนของโค้ดและฟังก์ชัน

ที่มา <https://sourcemaking.com/refactoring/smells/large-class>