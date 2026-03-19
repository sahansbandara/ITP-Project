# Project Brief — Yatara Ceylon (ITP-Project)

## Project Name
Yatara Ceylon — Premium Sri Lanka Travel & Tourism Platform

## Team
- University: SLIIT
- Module: ITP (Information Technology Project)
- Group: 6 Members
- Repo: https://github.com/sahansbandara/ITP-Project

## Problem
Sri Lanka's tourism industry lacks a unified digital platform that handles tour booking, vehicle fleet management, partner coordination, and finance tracking in one place. Existing solutions are fragmented.

## Goal
Build a full-stack travel management platform with public-facing pages (tour packages, destinations, vehicle hire, booking requests) and an admin dashboard (user management, fleet, bookings, finance, partner management).

## Primary Users
- **Tourists**: Browse packages, destinations, vehicles; make booking requests; pay online
- **Admin/Staff**: Manage users, bookings, vehicles, partners, invoices, notifications
- **Partners (Hotels/Services)**: Apply for partnership, manage service blocks

---

# 6-Member Branch Assignments

## Member 1 — Account Management + Shared Layout
**Branch**: `feature/account-management`
**SLIIT ID**: IT21381768

### Day 1 — Models & API Routes
- src/models/User.ts
- src/app/api/auth/login/route.ts, register/route.ts, me/route.ts, logout/route.ts
- src/app/api/users/route.ts, [id]/route.ts, [id]/toggle/route.ts
- src/lib/auth.ts, auth-edge.ts, rbac.ts

### Day 2 — Dashboard Pages
- src/app/dashboard/users/page.tsx, new/page.tsx, [id]/page.tsx
- src/app/dashboard/profile/page.tsx
- src/components/dashboard/UserForm.tsx, UserTable.tsx, ProfileClient.tsx

### Day 3 — Public Pages
- src/app/auth/login/page.tsx, src/app/login/page.tsx
- src/middleware.ts

### Day 4 — Shared Layout & Config
- src/components/layout/Navbar.tsx, Footer.tsx, DashboardSidebar.tsx, NotificationBell.tsx
- src/app/layout.tsx, dashboard/layout.tsx, (public)/layout.tsx
- package.json, tsconfig.json, next.config.ts, tailwind.config.ts, postcss.config.mjs

---

## Member 2 — Products & Content + Homepage
**Branch**: `feature/products-content`
**SLIIT ID**: IT21381218

### Day 1 — Models & API Routes
- src/models/Package.ts, Destination.ts, District.ts, DistrictPlace.ts, FAQ.ts, GalleryPost.ts, Testimonial.ts, CustomPlan.ts
- src/app/api/packages/, destinations/, districts/, places/, faqs/, gallery/, testimonials/, plans/, trip/, seed-packages/
- src/data/destinations.ts, tourCategories.ts, transfers.ts, places/
- src/lib/tourUtils.ts, trip/, regions.ts, districts.ts

### Day 2 — Dashboard Pages
- src/app/dashboard/packages/*, destinations/*
- src/components/dashboard/PackageForm.tsx, PackageTable.tsx, DestinationForm.tsx, DestinationTable.tsx

### Day 3 — Public Pages
- src/app/(public)/packages/*, destinations/*, tours/*, build-tour/*, guide/*, faq/*, about/*
- src/components/public/PackageCard.tsx, PackageFilters.tsx, DestinationCard.tsx, etc.
- public/images/packages/*, tours/*, districts/*, regions/*

### Day 4 — Homepage Sections
- src/app/(public)/page.tsx
- src/components/public/HeroSection.tsx, HeroSplit.tsx, HowItWorks.tsx, BuildTourTeaser.tsx, etc.
- public/images/home/*, parallax/*, themes/*, Hero-Section.mp4

---

## Member 3 — Vehicle Fleet + UI Components
**Branch**: `feature/vehicle-fleet`
**SLIIT ID**: IT21293504

### Day 1 — Models & API Routes
- src/models/Vehicle.ts, VehicleBlock.ts
- src/app/api/vehicles/route.ts, [id]/route.ts, blocks/route.ts

### Day 2 — Dashboard Pages
- src/app/dashboard/vehicles/*, fleet/*
- src/components/dashboard/VehicleForm.tsx, VehicleTable.tsx, VehicleBlockManager.tsx, fleet/FleetCalendar.tsx

### Day 3 — Public Pages
- src/app/(public)/vehicles/page.tsx, transfers/*
- src/components/public/VehicleCard.tsx, VehicleFilters.tsx, TransfersTeaser.tsx, transfers/*
- public/images/vehicles/*

### Day 4 — UI Components
- All files in src/components/ui/*

---

## Member 4 — Booking & Reservation + Shared Dashboard
**Branch**: `feature/booking-reservation`
**SLIIT ID**: IT21381768

### Day 1 — Models & API Routes
- src/models/Booking.ts, BookingPartnerAssignment.ts, Notification.ts, SupportTicket.ts
- src/app/api/bookings/, booking-partners/, public/, notifications/, tickets/

### Day 2 — Dashboard Pages
- src/app/dashboard/bookings/*, my-bookings/*, support/*, notifications/*
- src/components/dashboard/BookingTable.tsx, MyBookingsClient.tsx, NotificationForm.tsx, NotificationTable.tsx, TicketTable.tsx, TicketReplyForm.tsx

### Day 3 — Public Pages
- src/app/(public)/booking-request/page.tsx, contact/page.tsx, inquire/page.tsx
- src/components/public/BookingRequestClient.tsx, InquireForm.tsx, ContactForm.tsx

### Day 4 — Shared Dashboard Components
- src/components/dashboard/DashboardHero.tsx, EmptyStateCard.tsx, GlassPanel.tsx, QuickActionCard.tsx, SectionHeader.tsx, StatCard.tsx
- src/app/dashboard/page.tsx

---

## Member 5 — Finance + Shared Utils & Styles
**Branch**: `feature/finance`
**SLIIT ID**: IT21293504

### Day 1 — Models & API Routes
- src/models/Payment.ts, Invoice.ts
- src/app/api/payments/, payhere/, invoices/, receipts/, reports/
- src/lib/payhere/config.ts, hash.ts

### Day 2 — Dashboard Pages
- src/app/dashboard/finance/page.tsx
- src/app/payment/return/page.tsx, ReceiptClient.tsx
- src/app/(public)/payment/cancel/page.tsx
- src/components/dashboard/PaymentTable.tsx, FinanceStats.tsx, InvoiceTable.tsx, finance/CreateInvoiceModal.tsx, RecordPaymentModal.tsx, FinalizeInvoiceButton.tsx

### Day 3 — Public Pages
- src/app/(public)/payment/*
- src/components/public/PackagePriceDisplay.tsx
- src/lib/CurrencyContext.tsx

### Day 4 — Shared Utils & Styles
- src/lib/mongodb.ts, utils.ts, constants.ts, validate.ts, validations.ts, audit.ts, rate-limit.ts, whatsapp.ts
- src/app/globals.css
- src/models/AuditLog.ts, Customer.ts

---

## Member 6 — Partner Management + Remaining Pages
**Branch**: `feature/partner-management`
**SLIIT ID**: IT21381218

### Day 1 — Models & API Routes
- src/models/Partner.ts, PartnerRequest.ts, PartnerService.ts, PartnerServiceBlock.ts
- src/app/api/partners/, partner-requests/, partner-service-blocks/

### Day 2 — Dashboard Pages
- src/app/dashboard/partners/*, admin-applications/*, partner-application/*, hotel/*
- src/components/dashboard/PartnerForm.tsx, PartnerTable.tsx, ServiceBlockManager.tsx

### Day 3 — Public Pages
- src/app/(public)/brands/*
- public/images/partners/*

### Day 4 — Remaining Public Components & Static Pages
- src/components/public/SocialProof.tsx, ProofStack.tsx, TestimonialsOverlay.tsx, RealExperiencesSection.tsx, TrustedByStrip.tsx
- src/app/(public)/services/*, careers/*, mice/*, news/*, offers/*, search/*
- src/components/public/SearchModal.tsx, ConciergeButton.tsx, SectionHeading.tsx, ParallaxDivider.tsx, MapWrapper.tsx, BespokeMapSection.tsx
- public/images/logo.svg, yatara-brand-block.svg, footer/*, dashboard-bg.webp, build-tour-hero.jpg

---

# Day 5 — Merge, Test & Documentation
- Project lead merges each feature branch to main using `git merge --no-ff`
- Resolve conflicts in shared files (package.json, middleware.ts, globals.css, layouts)
- Run final QA: build, lint, test key workflows
- Push final merged main to origin

---

# Acceptance Criteria

## Global
- [ ] Project builds without errors (`npm run build`)
- [ ] No console errors in production flow
- [ ] Responsive on mobile, tablet, desktop
- [ ] All API routes return proper error responses
- [ ] Auth-protected routes enforce RBAC
- [ ] Forms validate with clear error messages
- [ ] Loading and error states handled everywhere
