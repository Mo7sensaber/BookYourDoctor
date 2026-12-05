# BookYourDoctor API

A RESTful API for booking doctor appointments with online payment, built with **ASP.NET Core (.NET 8)**. Patients browse doctors and their available slots, book an appointment, and pay for it through **Paymob**. Doctors manage their profile and slots.

## Features

- **Authentication:** registration and login with ASP.NET Core Identity and JWT bearer tokens, plus an email availability check.
- **Specialties:** create, read, update and delete.
- **Doctors:** create and edit a doctor profile (specialty, bio, session price) linked to a user account, and manage available time slots (add, edit, delete, list).
- **Appointments:** book a slot, list appointments per doctor or per patient, change status (`Pending`, `Confirmed`, `Cancelled`) and cancel.
- **Payments with Paymob:** generate a checkout link for an appointment using the Paymob Intention API and Unified Checkout. Every attempt is stored as a `PaymentTransaction` (`Pending`, `Success`, `Failed`), and a successful payment confirms the appointment.

## Payment flow

1. The patient books a slot, and the appointment is created as `Pending`.
2. The patient calls `POST /api/Payment/GetPaymentLink/{appointmentId}` with a JWT.
3. The API creates a Paymob payment intention for the doctor's session price (EGP) using the Paymob secret key on the server, saves a `Pending` transaction, and returns the checkout URL.
4. The patient pays on Paymob's hosted checkout page.
5. Paymob calls `GET /api/PaymobWebhook/callback` with the result. The transaction is marked `Success` or `Failed`, and a successful payment sets the appointment to `Confirmed`.

## Tech stack

| Area | Technology |
| --- | --- |
| Framework | ASP.NET Core Web API, .NET 8 |
| Database | SQL Server, Entity Framework Core 8 (code first, migrations) |
| Auth | ASP.NET Core Identity, JWT Bearer |
| Payments | Paymob (Intention API, Unified Checkout) |
| Mapping | AutoMapper |
| Docs | Swagger / OpenAPI (Swashbuckle) |

## Architecture

```
BookYourDoctor/        Host: Program.cs, configuration, DI setup
Presentation/          API controllers
Service/               Business logic, Paymob integration, specifications
ServiceAbestraction/   Service interfaces
Domain/                Entities and repository / unit of work / specification contracts
Persistanse/           EF Core contexts, migrations, generic repository, unit of work
Shared/                DTOs (including Paymob request / response models)
```

Patterns used: Repository, Unit of Work, Specification, dependency injection, DTOs with AutoMapper.

User accounts live in a separate Identity database. `Doctor` stores the user's id as a plain column (no foreign key), and the service layer combines doctors with their user names when returning data.

## Getting started

**Prerequisites:** .NET 8 SDK, SQL Server, the EF Core CLI (`dotnet tool install --global dotnet-ef`), and a Paymob account in test mode.

```bash
git clone https://github.com/Mo7sensaber/BookYourDoctor.git
cd BookYourDoctor
```

Keep secrets out of the repo with user-secrets:

```bash
dotnet user-secrets init --project BookYourDoctor
dotnet user-secrets set "JWT:SecretKey" "<your-long-random-secret>" --project BookYourDoctor
dotnet user-secrets set "PaymobSettings:SecretKey" "<paymob-secret-key>" --project BookYourDoctor
dotnet user-secrets set "PaymobSettings:PublicKey" "<paymob-public-key>" --project BookYourDoctor
dotnet user-secrets set "PaymobSettings:IntegrationId" "<paymob-integration-id>" --project BookYourDoctor
```

Default connection strings are in `BookYourDoctor/appsettings.json` (SQL Server on `.` with Windows authentication). Create both databases from the migrations:

```bash
dotnet ef database update --project Persistanse --startup-project BookYourDoctor --context ContextBooking
dotnet ef database update --project Persistanse --startup-project BookYourDoctor --context IdentityContext
```

Run the API:

```bash
dotnet run --project BookYourDoctor --launch-profile http
```

Swagger UI opens at `http://localhost:5179/swagger`. Register or log in, click **Authorize**, and enter `Bearer <token>`. Use Paymob's test credentials and test cards from the Paymob documentation to try the payment flow.

## API overview

| Module | Endpoints |
| --- | --- |
| Authentication | `POST /api/Authentication/register`, `POST /api/Authentication/login`, `GET /api/Authentication/emailexist?email=` |
| Specialty | `GET /api/Specialty`, `GET /api/Specialty/GetSpecialtyById?id=`, `POST /api/Specialty`, `PUT /api/Specialty?id=`, `DELETE /api/Specialty?id=` |
| Doctor | `GET /api/Doctor/GetAllDoctors`, `GET /api/Doctor/GetDoctorByID?id=`, `POST /api/Doctor/AddDoctor`, `POST /api/Doctor/EditDoctor`, `DELETE /api/Doctor/DeleteDoctor` |
| Slots | `GET /api/Doctor/GetDoctorSlots?id=`, `POST /api/Doctor/AddDoctorSlot`, `POST /api/Doctor/EditDoctorSlot`, `DELETE /api/Doctor/DeleteDoctorSlot` |
| Appointment | `POST /api/Appointment/CreateAppointment`, `GET /api/Appointment/GetAllAppointPerDoctor?doctorId=`, `GET /api/Appointment/GetAllAppointPerPatient?patientId=`, `PUT /api/Appointment/ChangeStatus`, `DELETE /api/Appointment/CancelAppointment` |
| Payment | `POST /api/Payment/GetPaymentLink/{appointmentId}` (JWT required) |
| Paymob callback | `GET /api/PaymobWebhook/callback` |

Request and response shapes are documented in Swagger.

## Current status and next steps

- **Authorization:** JWT authentication is in place, but role-based authorization (admin, doctor, patient) is not enforced yet, except on the payment endpoint.
- **Payment callbacks:** the callback updates the transaction from Paymob's response. Verifying Paymob's HMAC signature is the next step before this is used in production.
- **Slots:** a slot can only be booked once (enforced by a unique constraint), but the `IsBooked` flag is not maintained yet.
- No automated tests and no Docker setup yet.

## Author

**Mohsen Saber**, Back-End Developer (ASP.NET Core)

- LinkedIn: https://www.linkedin.com/in/mohsen-saber-4b04bb259
- GitHub: https://github.com/Mo7sensaber
