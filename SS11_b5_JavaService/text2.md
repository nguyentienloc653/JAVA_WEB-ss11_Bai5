# Bao cao ngan: Kiem thu Booking Microservices

## 1. Phan tich van de

Voi monolithic, phan lon code nam trong mot ung dung nen viec test va debug don gian hon. Voi microservices, he thong bi chia thanh UserService, BookingService, NotificationService, moi service co database rieng va giao tiep qua REST API. Vi vay loi co the xay ra o nhieu diem hon.

Nhung kho khan chinh:

- Service nay thay doi API co the lam service khac hong.
- Database rieng lam viec dong bo du lieu kho hon.
- Goi API qua network co the gap timeout, loi ket noi hoac response sai format.
- Moi service deploy doc lap nen de xay ra lech version.
- Kiem thu thu cong khong theo kip toc do phat trien.

Unit Test la can thiet nhung khong du. No chi test logic rieng le, khong dam bao cac service noi chuyen dung voi nhau. Vi du BookingService co the pass Unit Test, nhung van fail khi UserService tra ve response khac contract.

## 2. Mo hinh Test Pyramid

Nen ap dung Test Pyramid cho moi microservice:

- 65% Unit Test: test logic nghiep vu, validate input, xu ly trung lich, rule dat lich.
- 25% Integration Test: test database, REST controller, repository, service layer va ket noi voi thanh phan that.
- 10% End-to-End Test: test cac luong quan trong tu dau den cuoi.

Cach chia nay giup pipeline nhanh nhung van bat duoc loi tich hop. E2E khong nen qua nhieu vi cham, kho viet va kho bao tri.

## 3. Cong cu de xuat

Unit Test:

- JUnit 5.
- Mockito.
- AssertJ.

Spring Test:

- `@DataJpaTest` cho repository.
- `@WebMvcTest` cho controller.
- `@SpringBootTest` cho test day du context.

Integration/API Test:

- Testcontainers de dung database that trong luc test.
- REST Assured de test REST API.
- WireMock neu can gia lap service ben ngoai.

Contract va E2E:

- Pact cho Consumer-driven Contract Testing.
- Cypress hoac Selenium neu co UI.
- REST Assured cho E2E o muc API.

## 4. Coverage va Quality Gate

Dung JaCoCo cho tung service. Moi service phai dat:

- 80% line coverage.
- 70% branch coverage.

Quality Gate nay nen duoc cau hinh trong Gradle/Maven va CI. Neu khong dat thi build fail. Muc tieu la ngan viec merge code chua du test, dac biet voi cac logic quan trong nhu tao booking, huy booking, kiem tra user ton tai, va gui notification.

Coverage cao khong dong nghia chac chan khong co loi, nhung no tao nen muc chat luong toi thieu va giup team co ky luat khi phat trien nhanh.

## 5. Kiem thu giao tiep giua services

Can kiem thu giao tiep bang nhieu lop:

- Integration Test: chay BookingService voi database that bang Testcontainers.
- Mock external service: dung WireMock de gia lap UserService hoac NotificationService khi can test rieng BookingService.
- Contract Test: dung Pact de dam bao consumer va provider thong nhat request/response.
- E2E Test: chay luong thuc te nhu dang ky user, dat lich, gui email/SMS.

Pact nen chay trong CI cua ca consumer va provider. Neu UserService sua API lam sai contract cua BookingService, pipeline phai bao loi ngay.

## 6. Dua vao CI/CD

Pipeline de xuat:

1. Developer push code: chay Unit Test va JaCoCo nhanh.
2. Tao Pull Request: chay Unit Test, Integration Test, Contract Test.
3. Merge vao main: bat buoc qua Quality Gate 80/70.
4. Build Docker image cho tung service.
5. Deploy len staging.
6. Chay E2E Test tren staging.
7. Chi deploy production neu tat ca test pass.

Nen tach test nhanh va test cham. Unit Test phai tra ket qua som. Integration Test va Contract Test chay trong PR. E2E Test chay truoc release de tranh lam pipeline qua cham.

## Ket luan

He thong Booking microservices can chien luoc test nhieu tang. Unit Test giup code nho chay dung, Integration Test bat loi database va API, Contract Test bao ve giao tiep giua services, con E2E Test dam bao cac luong nghiep vu chinh van hoat dong. Ket hop voi JaCoCo va CI/CD, team co the phat trien nhanh ma van giu chat luong on dinh.
