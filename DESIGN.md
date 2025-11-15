**Role:**  
You are a professional UI/UX designer creating a business application interface for small business owners and freelancers in Latin America.

**Task:**  
Design a modern, intuitive service quotation page that allows users to create and manage professional quotes. The interface should facilitate easy input of client information, dynamic addition of service items, automatic calculations, and seamless PDF generation without triggering browser print dialogs.

---

## Format & Layout

### **Header Section**
- Company logo placeholder (left)  
- Quotation number and date (right)

### **Client Information Card**
- Clean form with fields for:
  - Client name  
  - Email  
  - Company name  
  - Quote date  

### **Services Table**
- Column headers:
  - **Descripción del Servicio | Cantidad | Precio Unitario (USD) | Subtotal (USD)**
- Add/remove row buttons with clear iconography  
- Responsive on mobile (stack columns vertically on small screens)

### **Calculations Panel**
- Right-aligned summary showing:
  - Subtotal  
  - Impuesto (%)  
  - Total in USD  

### **Footer Section**
- Text area for notes / terms and conditions

### **Action Buttons**
- **"Descargar PDF"** (primary)  
- **"Limpiar Formulario"** (secondary)

---

## Context
This tool will be used by Spanish-speaking entrepreneurs in El Salvador and Latin America who need to generate professional quotations quickly. Users range from freelancers to small business owners with varying levels of technical expertise. The tool must feel professional yet approachable, inspiring confidence in their clients.

---

## Visual Style & Constraints

- **Language:** All labels, buttons, and placeholder text must be in Spanish  
- **Currency:** Use USD ($) with formatting like `$1,500.00`  
- **Color Scheme:** Professional blue/white palette  
  - Suggested: `#2563EB` for primary actions  
  - `#F3F4F6` for background sections  
- **Typography:** Clean, readable sans-serif fonts; larger text for totals  
- **Spacing:** Generous whitespace to avoid clutter  
- **Mobile-First:** Touch-friendly buttons (min 44x44px)  
- **PDF Download:** "Descargar PDF" button must generate PDF directly (no print dialog)  
- **Accessibility:** WCAG AA color contrast and clear hierarchy

---

## Specific Component Requirements

### **Client Info Card**
- Labeled inputs with placeholders such as:
  - "Nombre del Cliente"  
  - "Correo Electrónico"  
  - "Empresa"

### **Service Line Items**
- “+” icon button to add rows (green accent)  
- “×” or trash icon to remove rows (subtle red)  
- Input fields with USD prefix ($) for prices

### **Tax Calculator**
- Dropdown or input for tax percentage (0–15%)  
- Auto-updates totals

### **Summary Box**
- Highlighted or bordered section showing the financial breakdown

### **Notes Section**
- Expandable text area labeled **"Notas y Términos"**

---

## Examples & Content

- **Quote number format:** `COT-2025-001`

### **Sample service items**
- "Diseño de Sitio Web | 1 | $1,500.00 | $1,500.00"  
- "Creación de Logo | 1 | $300.00 | $300.00"  
- "Mantenimiento Mensual | 3 | $200.00 | $600.00"

- **Tax example:** 13% IVA (El Salvador)  
- **Placeholder notes:** "Válida por 30 días. Pago 50% adelantado."

---

## Behavioral Notes

- Show validation states (red border for required empty fields)  
- Disable **"Descargar PDF"** until required fields are complete  
- Running totals update in real time while typing  
- Success message after PDF generation:
  - **"¡Cotización descargada exitosamente!"**