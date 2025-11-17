# ImedView Frontend Application - Complete URL/Route Documentation

## Route Statistics

**Total Routes Documented**: **146 routes** across 4 portals

| Portal | Port | Routes | Description |
|--------|------|--------|-------------|
| Admin Portal | 4200 | 102 | Main administrative interface |
| Client Portal | 4201 | 21 | Client/attorney interface |
| Facility Portal | 4202 | 4 | Medical facility interface |
| Physician Expert Portal | 4203 | 19 | Physician interface |

**Last Updated**: 2025-11-17

---

## Application Overview

ImedView consists of **4 Angular applications** running on different ports:
- **Admin Portal** (Port 4200) - Main administrative interface
- **Client Portal** (Port 4201) - Client/attorney interface
- **Facility Portal** (Port 4202) - Medical facility interface
- **Physician Expert Portal** (Port 4203) - Physician interface

---

## 🔧 **Admin Portal (Port 4200) - Main Application**

### **Authentication & Access**
| URL | Page/Component | Description | Access Level | Request Type | Classification Reasoning |
|-----|----------------|-------------|-------------|--------------|-------------------------|
| `/login` | LoginOldStyleComponent | Main login page | Public | Page (GET) | Displays login form for user input |
| `/forgotpassword` | ForgotPasswordOldStyleComponent | Password recovery | Public | Page (GET) | Displays password recovery form |
| `/resetpassword` | ResetPasswordOldStyleComponent | Password reset form | Public | Page (GET) | Displays password reset form |
| `/adminaccess` | AdminAccessOldStyleComponent | Admin access portal | Public | Page (GET) | Displays admin access form |
| `/verify-2fa` | TwoFactorComponent | Two-factor authentication | Public | Page (GET) | Displays 2FA verification form |
| `/my-profile` | UserDetailComponent | Current user profile | Authenticated | Page (GET) | Displays/edits user profile |

### **Dashboard & Home**
| URL | Page/Component | Description | Access Level | Request Type | Classification Reasoning |
|-----|----------------|-------------|-------------|--------------|-------------------------|
| `/home` | BaseDashboardComponent | Main dashboard home | Authenticated | Page (GET) | Displays main dashboard UI |
| `/settings` | BaseDashboardComponent | Application settings | Authenticated | Page (GET) | Displays application settings |
| `/poc` | PocComponent | Proof of concept page | Case Management | Page (GET) | Displays proof of concept content |

### **Case Management - Core Business Functions**
| URL | Page/Component | Description | Access Level | Request Type | Render Type | Classification Reasoning |
|-----|----------------|-------------|-------------|--------------|-------------|-------------------------|
| `/cases` | ImedClaimsComponent | Cases list/search | Case Management | GET | Full Page | Displays list of cases with search functionality |
| `/cases/:claimTypeId/add` | ImedClaimDetailComponent | Add new case | Case Management (Full) | POST | Full Page (Header + Tabs) | Form to create new case; renders with ImedClaimHeaderComponent |
| `/cases/:imedClaimId` | ImedClaimDetailComponent | Case detail view | Case Management | GET/PATCH | Full Page (Header + Tabs) | View/edit case; main tab in ImedClaimHeaderComponent |
| `/cases/:imedClaimId/communication-logs` | CommunicationLogsComponent | Case communication history | Case Management | GET | Full Page | Standalone page displaying communication logs |
| `/cases/:imedClaimId/follow-ups` | ImedClaimFollowupsComponent | Case follow-ups list | Case Management | GET | Tab | Tab within case detail page showing follow-ups list |
| `/cases/:imedClaimId/follow-ups/add` | ImedClaimFollowupDetailComponent | Add case follow-up | Case Management | POST | Tab | Tab with form to create new case follow-up |
| `/cases/:imedClaimId/follow-ups/:followupId` | ImedClaimFollowupDetailComponent | Case follow-up detail | Case Management | GET/PATCH | Tab | Tab to view/edit specific follow-up |
| `/cases/:imedClaimId/services` | ImedClaimServicesComponent | Case services list | Case Management | GET | Tab | Tab within case detail page showing services list |
| `/cases/:imedClaimId/services/add` | ImedClaimServiceDetailComponent | Add new service | Case Management (Full) | POST | Tab (with Header) | Tab with form to create new service; has ImedClaimServiceHeaderComponent |
| `/cases/:imedClaimId/services/:serviceId` | ImedClaimServiceDetailComponent | Service detail view | Case Management | GET/PATCH | Tab (with Header + Nested Tabs) | Tab to view/edit service; contains nested tabs for status, appointments, etc. |
| `/cases/:imedClaimId/services/:serviceId/status-logs` | ImedClaimServiceStatusLogsComponent | Service status history | Case Management | GET | Nested Tab | Nested tab within service detail showing status history |
| `/cases/:imedClaimId/services/:serviceId/appointments` | ImeAppointmentsComponent | IME appointments | Case Management | GET | Nested Tab | Nested tab within service detail for appointments |
| `/cases/:imedClaimId/services/:serviceId/communication-logs` | CommunicationLogsComponent | Service communications | Case Management | GET | Nested Tab | Nested tab within service detail for communication logs |
| `/cases/:imedClaimId/services/:serviceId/follow-ups` | ImedClaimServiceFollowupsComponent | Service follow-ups | Case Management | GET | Nested Tab | Nested tab within service detail showing follow-ups list |
| `/cases/:imedClaimId/services/:serviceId/follow-ups/add` | ImedClaimServiceFollowupDetailComponent | Add service follow-up | Case Management | POST | Nested Tab | Nested tab with form to create service follow-up |
| `/cases/:imedClaimId/services/:serviceId/follow-ups/:followupId` | ImedClaimServiceFollowupDetailComponent | Service follow-up detail | Case Management | GET/PATCH | Nested Tab | Nested tab to view/edit service follow-up |
| `/cases/:imedClaimId/services/:serviceId/notes` | ImedClaimAdjusterInquiriesListComponent | Adjuster inquiry notes | Case Management | GET | Nested Tab | Nested tab within service detail for adjuster notes |
| `/cases/:imedClaimId/addresses` | SharedEntitiesListComponent | Case addresses | Case Management | GET | Tab | Tab within case detail showing addresses list |
| `/cases/:imedClaimId/addresses/:addressId` | SharedEntitiesInfoComponent | Case address detail | Case Management | GET/PATCH | Tab | Tab to view/edit specific case address |
| `/cases/:imedClaimId/email-addresses` | SharedEntitiesListComponent | Case email addresses | Case Management | GET | Tab | Tab within case detail showing email addresses list |
| `/cases/:imedClaimId/email-addresses/:emailId` | SharedEntitiesInfoComponent | Case email detail | Case Management | GET/PATCH | Tab | Tab to view/edit specific email address |
| `/cases/:imedClaimId/phone-numbers` | SharedEntitiesListComponent | Case phone numbers | Case Management | GET | Tab | Tab within case detail showing phone numbers list |
| `/cases/:imedClaimId/phone-numbers/:phoneId` | SharedEntitiesInfoComponent | Case phone detail | Case Management | GET/PATCH | Tab | Tab to view/edit specific phone number |
| `/merge-cases` | ImedClaimMergeCasesComponent | Merge multiple cases | Merge Cases (Full) | POST | Full Page | Form to select and merge multiple cases |

### **Address Books & Contact Management**
| URL | Page/Component | Description | Access Level | Request Type | Render Type | Classification Reasoning |
|-----|----------------|-------------|-------------|--------------|-------------|-------------------------|
| `/address-books` | AddressBooksComponent | Address books list | Address Books | GET | Full Page | Displays list of address books with search |
| `/address-books/add` | AddressBookDetailComponent | Add new address book | Address Books (Full) | POST | Full Page (Header + Tabs) | Form to create new address book; renders with AddressBookHeaderComponent |
| `/address-books/add/individual` | AddressBooksAddIndividualComponent | Add individual contact | Address Books (Full) | POST | Tab | Tab within add page for individual contact type |
| `/address-books/add/facility` | AddressBooksAddFacilityComponent | Add facility contact | Address Books (Full) | POST | Tab | Tab within add page for facility contact type |
| `/address-book-follow-ups` | AddressBookFollowUpsComponent | Address book follow-ups list | Address Books | GET | Full Page | Displays list of address book follow-ups |
| `/address-books/:addressBookId` | AddressBookDetailComponent | Address book detail | Address Books | GET/PATCH | Full Page (Header + Tabs) | View/edit address book; main tab in AddressBookHeaderComponent |
| `/address-books/:addressBookId/individuals` | IndividualsComponent | Individuals list | Address Books | GET | Tab | Tab within address book showing individuals list |
| `/address-books/:addressBookId/individuals/add` | IndividualDetailComponent | Add new individual | Address Books (Full) | POST | Tab (with Header) | Tab with form to create new individual; has IndividualHeaderComponent |
| `/address-books/:addressBookId/individuals/:individualId` | IndividualDetailComponent | Individual detail | Address Books | GET/PATCH | Tab (with Header + Nested Tabs) | Tab to view/edit individual; contains nested tabs for emails, phones, etc. |
| `/address-books/:addressBookId/individuals/:individualId/email-addresses` | SharedEntitiesListComponent | Individual emails | Address Books | GET | Nested Tab | Nested tab showing individual's email addresses list |
| `/address-books/:addressBookId/individuals/:individualId/email-addresses/:emailId` | SharedEntitiesInfoComponent | Individual email detail | Address Books | GET/PATCH | Nested Tab | Nested tab to view/edit specific email address |
| `/address-books/:addressBookId/individuals/:individualId/phone-numbers` | SharedEntitiesListComponent | Individual phones | Address Books | GET | Nested Tab | Nested tab showing individual's phone numbers list |
| `/address-books/:addressBookId/individuals/:individualId/phone-numbers/:phoneId` | SharedEntitiesInfoComponent | Individual phone detail | Address Books | GET/PATCH | Nested Tab | Nested tab to view/edit specific phone number |
| `/address-books/:addressBookId/individuals/:individualId/follow-ups` | IndividualFollowupsComponent | Individual follow-ups | Address Books | GET | Nested Tab | Nested tab showing individual's follow-ups list |
| `/address-books/:addressBookId/individuals/:individualId/follow-ups/add` | IndividualFollowupDetailComponent | Add individual follow-up | Address Books | POST | Nested Tab | Nested tab with form to create individual follow-up |
| `/address-books/:addressBookId/individuals/:individualId/follow-ups/:followupId` | IndividualFollowupDetailComponent | Individual follow-up detail | Address Books | GET/PATCH | Nested Tab | Nested tab to view/edit specific follow-up |
| `/address-books/:addressBookId/individuals/:individualId/physician-followups` | PhysicianFollowupsComponent | Physician follow-ups | Address Books | GET | Nested Tab | Nested tab showing physician follow-up logs |
| `/address-books/:addressBookId/individuals/:individualId/physician-statuses` | PhysicianStatusLogsComponent | Physician status logs | Address Books | GET | Nested Tab | Nested tab showing physician status log history |
| `/address-books/:addressBookId/individuals/:individualId/physician-vacations` | PhysicianVacationsComponent | Physician vacations | Address Books | GET | Nested Tab | Nested tab showing physician vacations list |
| `/address-books/:addressBookId/individuals/:individualId/physician-vacations/add` | PhysicianVacationDetailComponent | Add physician vacation | Address Books | POST | Nested Tab | Nested tab with form to create physician vacation |
| `/address-books/:addressBookId/individuals/:individualId/physician-vacations/:vacationId` | PhysicianVacationDetailComponent | Physician vacation detail | Address Books | GET/PATCH | Nested Tab | Nested tab to view/edit specific vacation |
| `/address-books/:addressBookId/individuals/:individualId/communication-logs` | CommunicationLogsComponent | Individual communications | Address Books | GET | Nested Tab | Nested tab showing individual's communication logs |
| `/address-books/:addressBookId/email-addresses` | SharedEntitiesListComponent | Address book emails | Address Books | GET | Tab | Tab within address book showing email addresses list |
| `/address-books/:addressBookId/email-addresses/:emailId` | SharedEntitiesInfoComponent | Address book email detail | Address Books | GET/PATCH | Tab | Tab to view/edit specific email address |
| `/address-books/:addressBookId/phone-numbers` | SharedEntitiesListComponent | Address book phones | Address Books | GET | Tab | Tab within address book showing phone numbers list |
| `/address-books/:addressBookId/phone-numbers/:phoneId` | SharedEntitiesInfoComponent | Address book phone detail | Address Books | GET/PATCH | Tab | Tab to view/edit specific phone number |
| `/address-books/:addressBookId/email-addresses-attorney-carrier` | SharedEntitiesListComponent | Attorney/Carrier emails | Address Books | GET | Tab | Tab showing attorney/carrier email addresses list |
| `/address-books/:addressBookId/email-addresses-attorney-carrier/:emailId` | SharedEntitiesInfoComponent | Attorney/Carrier email detail | Address Books | GET/PATCH | Tab | Tab to view/edit attorney/carrier email |
| `/address-books/:addressBookId/addresses` | AddressesComponent | Physical addresses | Address Books | GET | Tab | Tab within address book showing physical addresses list |
| `/address-books/:addressBookId/addresses/add` | AddressDetailComponent | Add new address | Address Books | POST | Tab (with Header) | Tab with form to create new address; has AddressHeaderComponent |
| `/address-books/:addressBookId/addresses/:addressId` | AddressDetailComponent | Address detail | Address Books | GET/PATCH | Tab (with Header) | Tab to view/edit specific address; has AddressHeaderComponent |
| `/physician-expert-statuses` | PhysicianExpertStatusesComponent | Physician/Expert statuses | Address Books | GET | Full Page | Displays list of physician/expert statuses |

### **Task Management**
| URL | Page/Component | Description | Access Level | Request Type | Render Type | Classification Reasoning |
|-----|----------------|-------------|-------------|--------------|-------------|-------------------------|
| `/tasks` | TasksComponent | Tasks list/dashboard | Tasks | GET | Full Page | Standalone page displaying list/dashboard of tasks |
| `/tasks/add` | TaskAddComponent | Add new task | Tasks (Full) | POST | Full Page | Standalone form to create new task |
| `/tasks/:taskId` | TaskDetailComponent | Task detail view | Tasks | GET/PATCH | Full Page | Standalone page to view/edit task details |
| `/tasks/:taskId/communication-logs` | CommunicationLogsComponent | Task communications | Tasks | GET | Full Page | Standalone page displaying task communication logs |

### **Document Management**
| URL | Page/Component | Description | Access Level | Request Type | Render Type | Classification Reasoning |
|-----|----------------|-------------|-------------|--------------|-------------|-------------------------|
| `/documentqueue` | DocumentQueueListComponent | Document queue management | Document Queue | GET | Full Page | Standalone page displaying and managing document queue |

### **User Management**
| URL | Page/Component | Description | Access Level | Request Type | Render Type | Classification Reasoning |
|-----|----------------|-------------|-------------|--------------|-------------|-------------------------|
| `/users` | UsersComponent | Users list | Users | GET | Full Page | Standalone page displaying list of users |
| `/users/add` | UserDetailComponent | Add new user | Users (Full) | POST | Full Page (Header) | Form to create new user; renders with UserHeaderComponent |
| `/users/:userId` | UserDetailComponent | User detail/edit | Users | GET/PATCH | Full Page (Header) | View/edit user; renders with UserHeaderComponent |
| `/roles` | UserRolesComponent | User roles list | User Roles | GET | Full Page | Standalone page displaying list of user roles |
| `/roles/add` | UserRoleDetailComponent | Add user role | User Roles (Full) | POST | Full Page (Header) | Form to create user role; renders with UserRoleHeaderComponent |
| `/roles/:userRoleId` | UserRoleDetailComponent | User role detail | User Roles | GET/PATCH | Full Page (Header) | View/edit user role; renders with UserRoleHeaderComponent |

### **Template Management**
| URL | Page/Component | Description | Access Level | Request Type | Render Type | Classification Reasoning |
|-----|----------------|-------------|-------------|--------------|-------------|-------------------------|
| `/dynamic-templates` | AutomatedTemplatesComponent | Automated templates list | Automated Templates | GET | Full Page | Standalone page displaying list of automated templates |
| `/dynamic-templates/add` | AutomatedTemplateAddComponent | Add automated template | Automated Templates (Full) | POST | Full Page (Header) | Form to create automated template; renders with AutomatedTemplateHeaderComponent |
| `/dynamic-templates/:automatedTemplateId` | AutomatedTemplateDetailComponent | Automated template detail | Automated Templates | GET/PATCH | Full Page (Header) | View/edit automated template; renders with AutomatedTemplateHeaderComponent |
| `/email-templates` | EmailTemplatesComponent | Email templates list | Email Templates | GET | Full Page | Standalone page displaying list of email templates |
| `/email-templates/add` | EmailTemplateDetailComponent | Add email template | Email Templates (Full) | POST | Full Page (Header) | Form to create email template; renders with EmailTemplateHeaderComponent |
| `/email-templates/:emailTemplateId` | EmailTemplateDetailComponent | Email template detail | Email Templates | GET/PATCH | Full Page (Header) | View/edit email template; renders with EmailTemplateHeaderComponent |
| `/letter-templates` | GeneratedLetterTemplatesComponent | Letter templates list | Letter Templates | GET | Full Page | Standalone page displaying list of letter templates |
| `/letter-templates/:generatedLetterTemplateId` | GeneratedLetterTemplateDetailComponent | Letter template detail | Letter Templates | GET/PATCH | Full Page (Header) | View/edit letter template; renders with GeneratedLetterTemplateHeaderComponent |

### **System Configuration**
| URL | Page/Component | Description | Access Level | Request Type | Render Type | Classification Reasoning |
|-----|----------------|-------------|-------------|--------------|-------------|-------------------------|
| `/managed-list` | ImedManagedListComponent | Managed list configuration | Managed List | GET | Full Page | Standalone page for managing system configuration lists |
| `/follow-up-types` | MasterFollowUpTypesComponent | Master follow-up types | Master Follow-up Types | GET | Full Page | Standalone page displaying list of master follow-up types |
| `/follow-up-types/add` | MasterFollowUpTypeAddComponent | Add follow-up type | Master Follow-up Types (Full) | POST | Full Page (Header) | Form to create follow-up type; renders with MasterFollowupTypeHeaderComponent |
| `/follow-up-types/:followupTypeId` | MasterFollowupTypeDetailComponent | Follow-up type detail | Master Follow-up Types | GET/PATCH | Full Page (Header) | View/edit follow-up type; renders with MasterFollowupTypeHeaderComponent |
| `/statuses` | MasterServiceStatussComponent | Master service statuses | Master Service Statuses | GET | Full Page | Standalone page displaying list of master service statuses |
| `/statuses/add` | MasterServiceStatusAddComponent | Add service status | Master Service Statuses (Full) | POST | Full Page (Header) | Form to create service status; renders with MasterServiceStatusHeaderComponent |
| `/statuses/:ServiceStatusId` | MasterServiceStatusDetailComponent | Service status detail | Master Service Statuses | GET/PATCH | Full Page (Header) | View/edit service status; renders with MasterServiceStatusHeaderComponent |
| `/address-book-follow-up-types` | AddressBookFollowUpTypesComponent | Address book follow-up types | Address Book Follow-up Types | GET | Full Page | Standalone page displaying list of address book follow-up types |
| `/address-book-follow-up-types/add` | AddressBookFollowUpTypeAddComponent | Add address book follow-up type | Address Book Follow-up Types (Full) | POST | Full Page (Header) | Form to create address book follow-up type; renders with AddressBookFollowupTypeHeaderComponent |
| `/address-book-follow-up-types/:addressBookFollowupTypeId` | AddressBookFollowupTypeDetailComponent | Address book follow-up type detail | Address Book Follow-up Types | GET/PATCH | Full Page (Header) | View/edit address book follow-up type; renders with AddressBookFollowupTypeHeaderComponent |

### **Task & Workflow Automation**
| URL | Page/Component | Description | Access Level | Request Type | Render Type | Classification Reasoning |
|-----|----------------|-------------|-------------|--------------|-------------|-------------------------|
| `/system-tasks` | SystemTaskListComponent | System tasks list | Task Status Followup Engine | GET | Full Page | Standalone page displaying list of system task templates |
| `/system-tasks/add` | AddSystemTaskFormComponent | Add system task | Task Status Followup Engine | POST | Full Page (Header) | Form to create system task template; renders with TaskStatusFollowupEngineHeaderComponent |
| `/system-tasks/associations` | SystemTaskAssociationsDetailComponent | System task associations | Task Status Followup Engine | GET/PATCH | Full Page (Header) | Manage system task associations; renders with TaskStatusFollowupEngineHeaderComponent |
| `/system-tasks/:taskTemplateId` | SystemTaskDetailComponent | System task detail | Task Status Followup Engine | GET/PATCH | Full Page (Header) | View/edit system task template; renders with TaskStatusFollowupEngineHeaderComponent |
| `/case-type/associations` | ImedClaimTypeFollowUpAssociationsDetailComponent | Case type associations | Task Status Followup Engine | GET/PATCH | Full Page (Header) | Manage case type follow-up associations; renders with ImedClaimFollowupEngineHeaderComponent |
| `/address-book-type/associations` | AddressBookTypeAssociationsDetailComponent | Address book type associations | Task Status Followup Engine | GET/PATCH | Full Page (Header) | Manage address book type associations; renders with AddressBookAssociationHeaderComponent |

### **System Administration**
| URL | Page/Component | Description | Access Level | Request Type | Render Type | Classification Reasoning |
|-----|----------------|-------------|-------------|--------------|-------------|-------------------------|
| `/audit-log-redirect/:entityType/:entityId` | AuditLogRedirectComponent | Audit log redirect | Authenticated | Action (Redirect) | No UI | Automatically redirects to entity from audit log; empty template, performs navigation in ngOnInit |
| `/redirect/:entityId` | RedirectComponent | Generic redirect handler | Authenticated | Action (Redirect) | No UI | Automatically redirects to case services; empty template, performs navigation in ngOnInit |

---

## 👥 **Client Portal (Port 4201)**

### **Authentication & Access**
| URL | Page/Component | Description | Access Level | Request Type | Render Type | Classification Reasoning |
|-----|----------------|-------------|-------------|--------------|-------------|-------------------------|
| `/login` | ClientPortalLoginComponent | Client portal login | Public | GET | Full Page | Displays client portal login form |
| `/forgotpassword` | ClientPortalForgotPasswordComponent | Password recovery | Public | GET | Full Page | Displays password recovery form |
| `/resetpassword` | ClientPortalResetPasswordComponent | Password reset | Public | GET | Full Page | Displays password reset form |
| `/requestaccess` | RequestAccessComponent | Request portal access | Public | POST | Full Page | Form to request client portal access |
| `/adminaccess` | AdminAccessComponent | Admin access | Public | GET | Full Page | Displays admin access form |
| `/clientaccess` | ClientAccessComponent | Client access verification | Public | GET | Full Page | Client access verification page |
| `/verify` | TwoFactorComponent | Two-factor authentication | Public | GET | Full Page | Displays 2FA verification form |

### **Client Functions**
| URL | Page/Component | Description | Access Level | Request Type | Render Type | Classification Reasoning |
|-----|----------------|-------------|-------------|--------------|-------------|-------------------------|
| `/home` | ImedClaimListComponent | Client dashboard/cases | Authenticated | GET | Full Page | Displays client dashboard with cases list |
| `/service-request` | ImedClaimRequestComponent | New service request | Public | POST | Full Page | Form to submit new service request |
| `/upload-documents` | UploadDocumentsComponent | Document upload | Authenticated | POST | Full Page | Form to upload client documents |
| `/my-profile` | UserDetailComponent | Client profile | Authenticated | GET/PATCH | Full Page | View/edit client profile |

### **Case Management**
| URL | Page/Component | Description | Access Level | Request Type | Render Type | Classification Reasoning |
|-----|----------------|-------------|-------------|--------------|-------------|-------------------------|
| `/cases` | ImedClaimListComponent | Cases list | Authenticated | GET | Full Page | Standalone page displaying client's cases |
| `/cases/:claimTypeId/add` | ImedClaimDetailComponent | Add new case | Authenticated | POST | Full Page (Header) | Form to create new case; renders with ImedClaimHeaderComponent |
| `/cases/:imedClaimId` | ImedClaimDetailComponent | Case detail view | Authenticated | GET/PATCH | Full Page (Header + Tabs) | View/edit case; main tab in ImedClaimHeaderComponent |
| `/cases/:imedClaimId/services` | ImedClaimServicesComponent | Case services list | Authenticated | GET | Tab | Tab within case detail showing services list |
| `/cases/:imedClaimId/services/:serviceId/followups` | ImedClaimServiceFollowupsComponent | Service follow-ups | Authenticated | GET | Nested Tab | Nested tab showing service follow-ups |
| `/cases/:imedClaimId/tasks` | TaskListComponent | Case tasks list | Authenticated | GET | Tab | Tab within case detail showing tasks list |
| `/cases/:imedClaimId/tasks/add` | TaskBasicInfoComponent | Add case task | Authenticated | POST | Nested Tab | Nested tab with form to create case task |
| `/cases/:imedClaimId/tasks/:taskId` | TaskBasicInfoComponent | Case task detail | Authenticated | GET/PATCH | Nested Tab | Nested tab to view/edit case task |

### **User Management**
| URL | Page/Component | Description | Access Level | Request Type | Render Type | Classification Reasoning |
|-----|----------------|-------------|-------------|--------------|-------------|-------------------------|
| `/users/add` | UserDetailComponent | Add user | Authenticated | POST | Full Page (Header) | Form to create new user; renders with UserHeaderComponent |
| `/users/:userId` | UserDetailComponent | User detail | Authenticated | GET/PATCH | Full Page (Header) | View/edit user; renders with UserHeaderComponent |

---

## 🏥 **Facility Portal (Port 4202)**

### **Facility Functions**
| URL | Page/Component | Description | Access Level | Request Type | Render Type | Classification Reasoning |
|-----|----------------|-------------|-------------|--------------|-------------|-------------------------|
| `/login` | FacilityPortalLoginComponent | Facility login | Public | GET | Full Page | Displays facility login form |
| `/confirm/:serviceId` | FacilityPortalConfirmationComponent | Service confirmation | Public | GET | Full Page | Displays service details for facility review; loads service data in ngOnInit |
| `/upload-documents/:serviceId` | UploadFacilityDocumentsComponent | Document upload | Public | POST | Full Page | Form for facility to upload documents for specific service |
| `/download-documents/:serviceId` | DocumentDownloadPopupComponent | Document download | Public | GET | Full Page | Page to download documents for specific service |

---

## 👨‍⚕️ **Physician Expert Portal (Port 4203)**

### **Authentication & Access**
| URL | Page/Component | Description | Access Level | Request Type | Render Type | Classification Reasoning |
|-----|----------------|-------------|-------------|--------------|-------------|-------------------------|
| `/login` | PhysicianExpertPortalLoginComponent | Physician login | Public | GET | Full Page | Displays physician portal login form |
| `/forgotpassword` | PhysicianExpertPortalForgotPasswordComponent | Password recovery | Public | GET | Full Page | Displays password recovery form |
| `/resetpassword` | ResetPasswordComponent | Password reset | Public | GET | Full Page | Displays password reset form |
| `/requestaccess` | RequestAccessComponent | Request access | Public | POST | Full Page | Form to request physician portal access |
| `/adminaccess` | AdminAccessComponent | Admin access | Public | GET | Full Page | Displays admin access form |
| `/clientaccess` | PhysicianExpertAccessComponent | Physician access | Public | GET | Full Page | Physician expert access verification page |
| `/verify` | TwoFactorComponent | Two-factor authentication | Public | GET | Full Page | Displays 2FA verification form |

### **Physician Functions**
| URL | Page/Component | Description | Access Level | Request Type | Render Type | Classification Reasoning |
|-----|----------------|-------------|-------------|--------------|-------------|-------------------------|
| `/home` | ImedClaimServiceListComponent | Physician dashboard | Authenticated | GET | Full Page | Displays physician dashboard with assigned services |
| `/services` | ImedClaimServiceListComponent | Assigned services list | Authenticated | GET | Full Page | Displays list of services assigned to physician |
| `/service/:serviceId` | ImedClaimServiceDetailComponent | Service detail view | Authenticated | GET/PATCH | Full Page (with Nested Routes) | View/edit service details; has child routes for tasks |
| `/service/:serviceId/tasks` | TaskListComponent | Service tasks list | Authenticated | GET | Nested Route | Nested route within service showing tasks list |
| `/service/:serviceId/tasks/add` | TaskBasicInfoComponent | Add service task | Authenticated | POST | Nested Route | Nested route with form to create service task |
| `/service/:serviceId/tasks/:taskId` | TaskBasicInfoComponent | Service task detail | Authenticated | GET/PATCH | Nested Route | Nested route to view/edit service task |
| `/my-profile` | UserDetailComponent | Physician profile | Authenticated | GET/PATCH | Full Page | View/edit physician profile |
| `/manage-locations` | ExamLocationsComponent | Exam locations management | Authenticated | GET/PATCH | Full Page | Manage physician exam locations |
| `/manage-email-addresses` | ExpertEmailAddressesComponent | Email addresses management | Authenticated | GET/PATCH | Full Page | Manage physician email addresses |
| `/upload-documents` | UploadDocumentsComponent | Upload physician documents | Authenticated | POST | Full Page | Form to upload physician documents |

### **User Management**
| URL | Page/Component | Description | Access Level | Request Type | Render Type | Classification Reasoning |
|-----|----------------|-------------|-------------|--------------|-------------|-------------------------|
| `/users/add` | UserDetailComponent | Add user | Authenticated | POST | Full Page (Header) | Form to create new user; renders with UserHeaderComponent |
| `/users/:userId` | UserDetailComponent | User detail | Authenticated | GET/PATCH | Full Page (Header) | View/edit user; renders with UserHeaderComponent |

