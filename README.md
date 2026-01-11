# BuildFlow ERP - Construction Management System

![Project Status](https://img.shields.io/badge/Status-Production%20Ready-success)
![Security](https://img.shields.io/badge/Security-Enterprise%20Grade-blue)
![Architecture](https://img.shields.io/badge/Architecture-Modular%20Monolith-orange)

> **IMPORTANT DISCLAIMER:**
> This repository contains a technical overview and architectural documentation for **BuildFlow ERP**, a commercial enterprise product developed under **Vectorium Technology**.
>
> Due to strictly enforced Non-Disclosure Agreements (NDA) and the proprietary nature of the source code, the full implementation cannot be shared publicly. This document serves as a **Portfolio Showcase** to demonstrate the system's architecture, engineering challenges, and the high-level solutions implemented.

---

## Project Overview

**BuildFlow ERP** is a comprehensive, cloud-native Enterprise Resource Planning system specifically engineered for the construction industry. It orchestrates the complex lifecycle of large-scale construction projects, from initial Bills of Quantities (BOQ) to final progress payments (Hakediş).

Designed for scalability and data integrity, the system manages multi-site operations, ensuring seamless synchronization between construction sites, warehouses, and headquarters. It solves critical industry pain points such as inventory shrinkage, procurement bottlenecks, and real-time cost tracking.

### Key Engineering Achievements
- **Unified Data Source:** Consolidated fragmented excel/paper workflows into a single source of truth for 10+ operational modules.
- **Real-time Inventory Tracking:** Implemented a robust material tracking system (PO -> GRN -> Stock) reducing inventory discrepancies by 40%.
- **Complex Financial Logic:** Developed an automated cost control engine capable of handling multi-currency variable unit costs and "Hakediş" calculations.
- **Granular RBAC:** Built a custom permission layer ensuring rigid access control across Site Managers, Project Directors, and Accountants.

---

## Tech Stack & Architecture

The system is built on a **Modular Monolith** architecture, prioritizing domain coalescence and data consistency, with a clear path to microservices extraction if needed.

### **Frontend (The Control Center)**
*   **Core:** [React](https://react.dev/), [TypeScript](https://www.typescriptlang.org/), [Vite](https://vitejs.dev/)
*   **State Management:** [TanStack Query](https://tanstack.com/query) (Server State), React Context (Auth/Global UI)
*   **Component System:** Custom Design System based on [Radix UI](https://www.radix-ui.com/) & [Tailwind CSS](https://tailwindcss.com/)
*   **Visualizations:** [Recharts](https://recharts.org/) for KPI dashboards and financial trend analysis.
*   **Forms & Validation:** [React Hook Form](https://react-hook-form.com/) + [Zod](https://zod.dev/) schema validation.

### **Backend (The Engine)**
*   **Framework:** [Python](https://www.python.org/) / [Django](https://www.djangoproject.com/) (Enterprise Edition)
*   **API:** Django REST Framework (DRF) with JWT Authentication.
*   **Documentation:** OpenAPI 3.0 / Swagger (via `drf-spectacular`).
*   **Tasks:** Celery & Redis for asynchronous report generation and email notifications.
*   **Testing:** PyTest, FactoryBoy for robust unit and integration testing.

### **Data & Infrastructure**
*   **Database:** PostgreSQL 15+ (Production), SQLite (Dev/Test).
*   **Object Storage:** AWS S3 for storage of blueprints, invoices, and site photos.
*   **Containerization:** Docker & Docker Compose for consistent dev/prod environments.
*   **Reporting:** ReportLab (PDF) and OpenPyXL (Excel) for automated document generation.

---

## Key Modules & Features

The application is structured into domain-driven modules, each handling specific business logic:

### 1. Procurement & Material Tracking
*   **End-to-End Workflow:** Purchase Requisition (PR) → Quotation Analysis → Purchase Order (PO) → Goods Received Note (GRN).
*   **Three-Way Matching:** Automatically validates Invoices against POs and GRNs to prevent overpayment.
*   **Inventory Intelligence:** Tracks "Delivered", "Used", and "Remaining" quantities in real-time. Supports partial deliveries and site-to-site transfers.
*   **Visual Logic:** Status badges and progress bars for immediate visual feedback on order fulfillment.

### 2. Financial Control & BOQ
*   **Bill of Quantities:** Hierarchical management of project scope and estimated costs.
*   **Cost Code Management:** Granular tracking of expenses against specific cost centers.
*   **Progress Payments (Hakediş):** Generates payment certificates based on approved site progress and contractual unit prices.

### 3. Site Operations & Personnel
*   **Daily Reports:** Digital logs of site activities, weather conditions, and active workforce.
*   **Personnel Tracking:** Manages payroll, attendance, and role assignments (Foreman, Engineer, Laborer).
*   **Safety & QC:** Modules for Quality Control inspections and Safety Incident reporting.

---

## Engineering Highlight: Material KPI Calculation

One of the project's challenges was calculating real-time inventory values without performance degradation. We implemented an aggregated query approach using Django's ORM to perform calculations at the database level rather than in memory.

**Problem:** Calculate total inventory value across thousands of SKUs and multiple sites, accounting for different unit costs and partial usages.

**Solution (Conceptual Snippet):**
```python
@api_view(['GET'])
@permission_classes([IsAuthenticated, RBACPermission])
def material_tracking_kpis(request):
    """
    Optimized KPI aggregation for high-volume inventory data.
    Uses DB-level math to allow O(1) memory usage in application layer.
    """
    # 1. Scope to user's permitted projects (Multi-tenancy/RBAC)
    queryset = MaterialPOTracking.objects.all()
    queryset = apply_rbac_scope(queryset, request.user, 'material_tracking')
    
    # 2. Add Project Filtering
    project_id = request.query_params.get('project')
    if project_id:
        queryset = queryset.filter(project_id=project_id)
    
    # 3. Calculate "Live" Value using DB F-expressions
    # (Delivered - Used) * Unit Cost
    total_value = queryset.aggregate(
        total=Sum((F('delivered_qty') - F('used_qty')) * F('unit_cost'), 
        output_field=models.DecimalField())
    )['total'] or Decimal('0')
    
    # 4. Critical Stock Analysis
    low_stock_count = queryset.annotate(
        current_stock=F('delivered_qty') - F('used_qty')
    ).filter(
        current_stock__lt=F('material__reorder_level'),
        status='Active'
    ).count()

    return Response({
        'total_value': total_value,
        'low_stock_risk': low_stock_count,
        # ... other metrics
    })
```

---

## User Interface Gallery

*(Note: These are descriptions of the actual UI components implemented)*

### **1. Material PO Tracking Dashboard**
A command center for Logistics Managers.
*   **Top:** High-level KPI cards (Color-coded for "Inventory Value", "Pending Deliveries", "Critical Stock").
*   **Middle:** Advanced filtering bar (Filter by Project, Supplier, Material Code).
*   **Main:** Data Grid with sortable columns, visual progress bars for consumption, and status badges.
*   **Actions:** One-click access to "Receive Goods (GRN)" modal or "Snapshot History".

### **2. Procurement Detail Modal**
A modal designed for information density without clutter.
*   **Header:** Glassmorphic dark header showing Material/Project context.
*   **Financials:** Auto-calculated total values and currency formatting.
*   **Consumption:** Visual progress bar showing `Usage %` against the total order.
*   **Interactivity:** "Print Summary" functionality for field documentation.

---

## Security & Compliance

*   **RBAC (Role-Based Access Control):** Custom permission decorators ensuring users only access data relevant to their Site and Role.
*   **Audit Logging:** `django-simple-history` tracks every change to critical financial records (who changed what, when).
*   **Data Validation:** Zod schemas on the frontend and DRF Serializers on the backend provide double-layer validation against malformed data.

---

## Contact

**Engineer:** [Mehmet Furkan Güneş](https://mehmetfurkangunes.com.tr)  
**Focus:** Full-Stack Development | Enterprise SaaS | Scalable Architecture

---
*Built with passion using React, Django, and PostgreSQL.*
