# HireFlow-App

A REST API for job management and recruitment, built with Laravel. It connects employers who post jobs with candidates who apply for them, while administrators oversee the platform.

This is a backend-only project. It provides APIs and has no frontend.

## Features

### Candidate
- Create and manage a profile
- Upload CVs and choose the current one
- Browse jobs and view company profiles
- Apply for jobs
- Report a job

### Employer
- Manage a company profile
- Post jobs
- View applications received for posted jobs
- Download candidate CVs
- Mark applications as selected or rejected

### Admin
- View all users, companies, jobs and applications
- View all activity logs
- Change a company's status to active or suspended

## User Roles

| Role | Responsibility |
|------|----------------|
| Admin | Monitors the platform and controls company status |
| Employer | Posts jobs and reviews applications |
| Candidate | Maintains a profile and CVs, and applies for jobs |

## Tech Stack

- PHP
- Laravel
- REST API with JSON responses
- Token-based authentication
- Role-based access control

## Application Flow

1. An employer registers and sets up a company profile.
2. The employer posts a job.
3. A candidate registers, completes a profile and uploads a CV.
4. The candidate selects a current CV and applies for a job.
5. The employer reviews the application and downloads the CV.
6. The employer marks the application as selected or rejected.

## API Routes

All routes start with /api. Every route except registration and login requires authentication.

### Authentication

| Method | Route | Description |
|--------|-------|-------------|
| POST | /api/v1/auth/register | Register as a candidate or employer |
| POST | /api/v1/auth/login | Log in |
| POST | /api/v1/auth/logout | Log out |

### Jobs and Companies

| Method | Route | Description |
|--------|-------|-------------|
| GET | /api/v1/jobs | List available jobs |
| GET | /api/v1/jobs/{job} | View job details |
| GET | /api/v1/guest/companies | View all companies |

### Candidate

| Method | Route | Description |
|--------|-------|-------------|
| GET | /api/v1/candidate/profile | View own profile |
| POST | /api/v1/candidate/profile | Create/Update a profile |
| DELETE | /api/v1/candidate/profile | Delete the profile |

| GET | /api/v1/candidate/cvs | List uploaded CVs |
| POST | /api/v1/candidate/cv | Download a CV |
| GET | /api/v1/candidate/cv/{id} | Remove a CV |
| DELETE | /api/v1/candidate/cv/{id} | Remove a CV |
| PATCH | /api/v1/candidate/cv/current/{id} | Set the current CV |

| GET | /api/v1/candidate/saved-jobs | List saved jobs |
| POST | /api/v1/candidate/saved-jobs/{job} | Save a job |
| DELETE | /api/v1/candidate/saved-jobs/{job} | Remove a saved job |
| POST | /api/v1/jobs/{job}/apply | Apply for a job |
| POST | /api/v1/jobs/{job}/report | Report a job |
| GET | /api/v1/candidate/reports | List own job reports |
| GET | /api/v1/candidate/applications | List own applications |
| GET | /api/v1/candidate/applications/{application} | View application details |

### Employer

| Method | Route | Description |
|--------|-------|-------------|

| POST | /api/v1/company/profile | Create company profile |
| GET | /api/v1/company/profile | View company profile |
| GET | /api/v1/company/logo | View company logo |
| DELETE | /api/v1/company/logo | Remove company logo |
| POST | /api/v1/job-categories | Create a job category |
| GET | /api/v1/employer/jobs | List own jobs |
| POST | /api/v1/employer/jobs | Post a job |
| GET | /api/v1/employer/jobs/{job} | View own job details |
| PUT | /api/v1/employer/jobs/{job} | Update a job |
| DELETE | /api/v1/employer/jobs/{job} | Delete a job |
| PATCH | /api/v1/employer/jobs/{job}/close | Close a job |
| GET | /api/v1/employer/jobs/{job}/applications | View applications for a job |
| GET | /api/v1/employer/applications/{application} | View application details |
| PATCH | /api/v1/employer/applications/{application}/status | Select or reject an application |
| GET | /api/v1/employer/statistics | View employer statistics |

### Admin

| Method | Route | Description |
|--------|-------|-------------|
| POST | /api/v1/job/categories | Create a job category |
| GET | /api/v1/job/categories | List job categories |
| GET | /api/v1/companies | List all companies |
| PATCH | /api/v1/company/{company}/status | Activate or suspend a company |
| GET | /api/v1/reports | List job reports |
| PATCH | /api/v1/reports/{report} | Update a job report |
| GET | /api/v1/users | List all users |
| GET | /api/v1/activity-logs | View activity logs |
## Getting Started

1. Clone the repository.
2. Install the PHP dependencies with Composer.
3. Copy the example environment file and add your database details.
4. Generate the application key.
5. Run the database migrations.
6. Start the Laravel development server.

