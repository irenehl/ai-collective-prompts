**Role:**  
You are an experienced full-stack developer specializing in React and modern web applications with expertise in creating professional business tools.

**Task:**  
Build a comprehensive service quotation page that allows users to create, customize, and send professional quotes to clients. The page should enable adding multiple service items, calculating totals automatically, and generating a downloadable PDF quote without triggering the browser's print dialog.

**Design Reference:**  
Follow the UI/UX design specifications provided in `/site-design.png`. Replicate the layout, color scheme, spacing, and component arrangement exactly as shown in the design file. The download design is in `/download-pdf.png`

**Format:**  
Create a React component using functional components with hooks. Use Tailwind CSS for styling to ensure a clean, professional appearance that matches the design. Use shadcn as well.  
The interface must include:

- A form for client information (nombre, correo electrónico, empresa, fecha)  
- A dynamic table for adding/removing service line items (descripción, cantidad, precio unitario USD, subtotal USD)  
- Automatic calculation of subtotal, tax/IVA (configurable %), and total in USD  
- Notes/terms section (Notas y Términos)  
- Action buttons for preview (Vista Previa) and download as PDF (Descargar PDF) — avoid using browser print dialog

**Context:**  
This quotation tool will be used by Spanish-speaking small business owners and freelancers in Latin America (particularly El Salvador). Users may not be tech-savvy, so the interface must be intuitive. The tool should work entirely in the browser without backend services initially. All interface text, labels, and buttons must be in Spanish.

**Constraints:**

- **Design Fidelity:** Study `/site-design.png` carefully and implement the exact visual design, including colors, typography, button styles, and layout structure.  
- Keep the component under **300 lines** of code.  
- **Language:** All UI elements must be in Spanish (labels, buttons, placeholders, validation messages).  
- **Currency:** Use USD exclusively with formatting like: `$1,500.00`.  
- **PDF Generation:** Use a library such as jsPDF or html2pdf.js to generate the PDF without triggering the print dialog.  
- Ensure mobile responsiveness (tablets and phones).  
- Use only built-in React hooks (`useState`, `useEffect`); no external state management.  
- Include form validation with Spanish error messages.  
- Ensure precise currency calculations (avoid floating-point errors).  
- PDF output must look clean and professional and must NOT include action buttons.

**Examples:**

Possible service items:

- "Diseño de Sitio Web - $1,500.00"  
- "Creación de Logo - $300.00"  
- "Mantenimiento Mensual - $200.00"

Additional details:

- Tax rates range from **0% to 13%** (El Salvador IVA = 13%).  
- Quote numbers follow: `COT-2025-001`.  
- Include a professional header section with space for business logo/name.  
- Form labels in Spanish: "Nombre del Cliente", "Correo Electrónico", "Empresa", "Fecha de Cotización".  
- Button labels: "Agregar Servicio", "Vista Previa", "Descargar PDF", "Limpiar".  
- Placeholder example: "Ej: Desarrollo de aplicación web personalizada".  
- Sample notes: "Válida por 30 días. Pago 50% adelantado, 50% contra entrega."

**Do not make any assumptions.**