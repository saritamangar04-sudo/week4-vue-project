# Week 4: UI/UX Integration & Performance Analysis

**Student Name:** Sarita Mangar  
**Course:** Web Engineering (Week 4)  
**Tech Stack:** Vue 3 (Composition API), Vite, Tailwind CSS  
**Live Repository:** [https://github.com/saritamangar/week4-vue-project](https://github.com/saritamangar/week4-vue-project)

---

## 📌 Project Overview
This repository contains the Week 4 engineering updates and performance analysis for our web application project. The primary focus of this sprint was translating UI designs into fully responsive layouts, establishing dynamic view management, and conducting baseline performance audits across desktop and mobile viewports.

---

## 🛠️ Key Technical Deliverables & Fixes

* **Responsive Breakpoint Architecture:** Integrated Vue 3 reactive state management (`isSidebarOpen`) with Tailwind CSS breakpoints to control layout components dynamically across mobile (`<640px`), tablet (`640px–1024px`), and desktop (`>1024px`) viewports.
* **Build Error Resolution:** Fixed critical CSS module import path issues inside `src/main.js` (`./style.css`), restoring local build compilation and Vite server stability.
* **Network Payload Optimization:** Configured Vite build minification options and chunk splitting to reduce large JavaScript bundle overhead identified during audit profiling.
* **Mobile Layout Containment:** Applied `overflow-x-auto` utility classes around wide data tables to eliminate horizontal viewport overflow on smaller displays.

---

## 📊 DevTools Lighthouse Audit Summary

Performance testing was conducted using Chrome DevTools Lighthouse under standardized CPU and network throttling conditions:

| Audit Metric | Desktop Result | Mobile Result | Target Standard | Status / Analysis |
| :--- | :--- | :--- | :--- | :--- |
| **Performance Score** | 70 / 100 | 55 / 100 | > 80 / 100 | Needs JS bundle chunking |
| **Accessibility Score** | 84 / 100 | 84 / 100 | > 80 / 100 | **PASSED** (Good semantic structure) |
| **First Contentful Paint (FCP)** | 2.0 s | 11.6 s | < 1.8 s | Impacted by CPU throttling |
| **Largest Contentful Paint (LCP)** | 3.5 s | 21.0 s | < 2.5 s | Heavy static payload delays LCP |
| **Total Blocking Time (TBT)** | 0 ms | 0 ms | < 200 ms | **PASSED** (Zero main thread lockup) |
| **Cumulative Layout Shift (CLS)** | 0 | 0 | < 0.1 | **PASSED** (High visual stability) |
| **Speed Index** | 2.0 s | 11.6 s | < 3.4 s | Requires static asset compression |

---

## 🚀 How to Run Locally

### Prerequisites
Make sure you have [Node.js](https://nodejs.org/) installed on your machine.

### Setup Instructions
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/saritamangar/week4-vue-project.git](https://github.com/saritamangar/week4-vue-project.git)
