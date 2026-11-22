---
name: java-guideline
description: ใช้เมื่อต้องการสร้างไฟล์เกี่ยวกับภาษา Java โดยจะเป็นตัวบอกว่า ควรสร้าง Class , Interface ชื่อแบบไหน สร้างไว้ตรงไหนของ Project ตัวไฟล์ควรมีประกาศอะไรบ้าง  
---

# Java Guideline

## When to Use
- เมื่อมีงานที่เกี่ยวกับการสร้างไฟล์ แก้ไขไฟล์ ย้ายไฟล์ ของภาษา Java
---

## โครงสร้าง Project

เมื่อจะทำการสร้างไฟล์หรือย้ายไฟล์จะต้องทำการดูก่อนว่าจะทำการสร้างไฟล์นั้นไว้ที่ใด โดย Project จะมีโครงสร้างแบบนี้


ตัวอย่าง Structure

```
├── api
│   └── controller
│       ├── PaymentController.java
│       └── dto
│           └── PaymentControllerDto.java
├── entity
│   └── User.java
├── repository
│   ├── UserRepository.java
│   └── dto
│       └── UserRepositoryDto.java
└── service
    ├── PaymentService.java
    ├── dto
    │   └── PaymentServiceDto.java
    └── impl
        └── BasicPaymentService.java
```

* package : api 
  เป็น package ที่เก็บส่วนรับการติดต่อจากภายนอก เช่น ส่วน controller ที่ใช้ http request , ส่วน queue ที่ใช้ในการ consume ข้อมูลจาก queue เป็นต้น

* package : api.controller
  เป็น package ที่เก็บ class : Controller ที่เป็นส่วนที่รับ Http Request จากภายนอก

* package : api.controller.dto
  เป็น package ไว้เก็บ dto ของ Controller โดยภายใน class นั้นจะมี Static class ที่บอกว่า Request , Response มี field อะไรบ้าง

* package : entity
  เป็น package ไว้เก็บ Entity ที่ใช้กับ JPA

* package : repository
  เป็น package ไว้เก็บ interface : repository ที่ใช้กับ JPA

* package : repository.dto
  เป็น package ไว้เก็บ dto ของ repository ในกรณีที่ repository นั้นไม่ได้ Return Entity ตรงๆ แต่ต้องการ return แค่ไม่กี่ field 

* package : service 
  เป็น package ที่ใช้เก็บ Interface ของ Service ว่า Service นี้มี method อะไรให้ใช้งานบ้าง

* package : service.impl
  เป็น package ที่ใช้เก็บ implementation class ที่ implement มาจาก Service

* package : service.dto
  เป็น package ไว้เก็บ dto Service โดยภายใน class นั้นจะมี static class ที่บอกว่า parameter ของ method มี field อะไรบ้าง 


## ประเภทไฟล์

ส่วนนี้เป็นส่วนอธิบายไฟล์ประเภทต่างๆว่ามีอะไรบ้าง และภายในไฟล์นั้นจะต้องประกาศอะไรบ้าง


### Entity

* หลักการตั้งชื่อ : [ชื่อที่ต้องการ]
  ตัวอย่างเช่น ถ้าต้องการสร้าง Enttiy เกี่ยวกับ User ตัว Entity จะชื่อ User

### Repository

* หลักการตั้งชื่อ : [ชื่อที่ต้องการ]Repository 
  ตัวอย่างเช่น ถ้าต้องการสร้าง Repository เกี่ยวกับ User จะทำการตั้งชื่อเป็น : UserRepository

* ตัวอย่างไฟล์

  ```java

  ```

### Controller

* หลักการตั้งชื่อ : [ชื่อที่ต้องการ]Controller 
  ตัวอย่างเช่น ถ้าเป็น Controller เกี่ยวกับ Payment จะทำการตั้งชื่อเป็น PaymentController หรือ ถ้าเกี่ยวกับการ Login จะทำการตั้งชื่อเป็น PaymentController

* ตัวอย่างไฟล์ 

  ```java

  package com.example.strucuture.api.controller;

  import com.example.strucuture.api.controller.dto.PaymentControllerDto;
  import org.springframework.web.bind.annotation.PostMapping;
  import org.springframework.web.bind.annotation.RequestBody;
  import org.springframework.web.bind.annotation.RestController;

  @RestController
  public class PaymentController {

      @PostMapping("payment/pay")
      public PaymentControllerDto.PayResponse pay(@RequestBody PaymentControllerDto.PayRequest request) {
        .
        .
        .
        .
        .
        .
      }

  }
  ```

### Service

* หลักการตั้งชื่อ : [ชื่อที่ต้องการ]Service
  ตัวอย่างเช่น ถ้าเป็น Service เกี่ยวกับ Payment จะทำการตั้งชื่อเป็น PaymentService

  ```java

  

  ```


### ServiceImpl

* หลักการตั้งชื่อ : [ชื่อที่ต้องการ]

* ตัวอย่างไฟล์

### Dto

* หลักการตั้งชื่อ : [ชื่อของ class หรือ Interface ที่ class นี้เป็น Dto ให้]Dto
  ตัวอย่างเช่น ถ้า Dto นี้เป็นของ PaymentService ตัว class นี้จะชื่อ PaymentServiceDto

* ตัวอย่างไฟล์

  ```java
  package com.example.strucuture.api.controller.dto;

  import lombok.AccessLevel;
  import lombok.Data;
  import lombok.NoArgsConstructor;
  import lombok.experimental.Accessors;

  import java.math.BigDecimal;
  import java.time.LocalDateTime;

  @NoArgsConstructor(access = AccessLevel.PRIVATE)
  public class PaymentControllerDto {


      @Accessors(chain = true)
      @Data
      public static class PayRequest {
          private String ownerAccount;
          private String shopAccount;
          private BigDecimal amount;
      }


      @Accessors(chain = true)
      @Data
      public static class PayResponse {
          private boolean success;
          private String errorMessage;
          private LocalDateTime transactionTime;
      }
  }
  ```