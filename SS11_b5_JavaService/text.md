# Chien luoc kiem thu cho Booking Microservice

## Phan 1 - Phan tich logic

Kien truc microservices kho kiem thu hon monolithic vi moi service co database rieng, API rieng va vong doi deploy rieng. Loi khong chi nam trong code cua tung service, ma con xuat hien khi UserService, BookingService va NotificationService goi nhau qua REST.

Mot so thach thuc chinh:

- Du lieu bi tach ra nhieu database, nen kho dam bao tinh nhat quan.
- API giua cac service co the thay doi va lam service khac bi loi.
- Loi mang, timeout, retry hoac response cham co the xay ra trong moi truong that.
- Moi service co the deploy doc lap, nen version khong dong bo.
- Kiem thu thu cong ton thoi gian va de bo sot loi tich hop.

Chi dua vao Unit Test la chua du. Unit Test chi chung minh logic ben trong mot ham hoac mot class chay dung. No khong dam bao BookingService goi dung API UserService, khong kiem tra database that, khong phat hien loi contract API, va khong mo phong duoc luong dat lich tu dau den cuoi.

## Phan 2 - Chien luoc kiem thu

### 1. Mo hinh kiem thu

De xuat dung Test Pyramid cho tung microservice:

- Unit Test: 60-70%. Kiem tra logic nghiep vu nho, chay nhanh, de bao tri.
- Integration Test: 20-30%. Kiem tra repository, database, REST API va ket noi giua cac thanh phan.
- End-to-End Test: 5-10%. Kiem tra luong quan trong nhu tao user, dat lich, gui thong bao.

Ly do: microservices can phan hoi nhanh khi code thay doi, nen Unit Test phai nhieu nhat. Tuy nhien loi thuong nam o tich hop, nen Integration Test va Contract Test phai du manh. E2E chi giu o muc vua phai vi cham va kho bao tri.

### 2. Cong cu va ky thuat

Unit Test:

- JUnit 5 de viet test.
- Mockito de mock dependency.
- AssertJ de viet assertion ro rang.

Integration Test:

- Spring `@DataJpaTest` de test repository.
- Spring `@WebMvcTest` de test controller.
- Spring `@SpringBootTest` khi can test ca service.
- Testcontainers de chay database that nhu PostgreSQL/MySQL trong container.
- REST Assured de test REST API.

End-to-End Test:

- Cypress hoac Selenium de test luong nguoi dung.
- REST Assured de test E2E o muc API neu chua co UI.

### 3. Chien luoc Testing Coverage

Moi microservice can cau hinh JaCoCo rieng. Quality Gate toi thieu:

- Line coverage: 80%.
- Branch coverage: 70%.

Neu service nao khong dat nguong nay thi pipeline phai fail. Dieu nay giup team khong merge code thieu test, giam rui ro pha vo tinh nang cu, va giu chat luong on dinh khi startup phat trien nhanh.

Coverage khong phai muc tieu duy nhat, nhung la hang rao toi thieu. Cac test phai tap trung vao logic dat lich, xu ly trung lich, validate user, va gui thong bao.

### 4. Kiem thu giao tiep giua cac service

Nen dung ket hop 3 cach:

- Integration Test voi Testcontainers: BookingService goi database that va mock API can thiet.
- Consumer-driven Contract Testing voi Pact: BookingService la consumer cua UserService, NotificationService co contract rieng. Neu provider thay doi response sai contract, CI se fail.
- E2E Test cho luong quan trong: tao user, dat lich thanh cong, NotificationService gui thong bao.

Contract Test rat quan trong vi no giup phat hien viec thay doi API lam hong service khac ma khong can chay toan bo he thong.

### 5. Tich hop vao CI/CD

Quy trinh de xuat:

- Khi developer push code: chay Unit Test, Checkstyle neu co, va JaCoCo.
- Khi tao Pull Request: chay Unit Test, Integration Test va Contract Test.
- Truoc khi merge vao main: bat buoc dat Quality Gate 80% line va 70% branch.
- Sau khi build image: chay E2E Test tren moi truong staging.
- Neu test fail: khong deploy len production.

CI/CD nen tao bao cao coverage va test result cho tung service. Cac test nhanh chay truoc de feedback som, cac test cham nhu E2E chi chay o staging hoac truoc release.

## Ket luan

Chien luoc tot nhat la khong dua vao mot loai test duy nhat. Unit Test giup code dung o muc nho, Integration Test giup phat hien loi ket noi, Contract Test bao ve API giua cac service, va E2E Test dam bao luong nghiep vu chinh hoat dong on dinh.
