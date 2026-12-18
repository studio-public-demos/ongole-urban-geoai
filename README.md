# Ongole Department Portal Dashboard Restore

**Purpose:** Restore the v3.2.1 Department monitoring dashboard at `https://ongolepoc.nebulacloud.ai/` until December 23, 2026.

**Current status:** The portal currently shows the showcase redirect page.

**Restore approach:**
1. Replace the showcase `index.html` with the Department dashboard HTML
2. Use MapLibre GL JS CDN (since local vendor directory not available)
3. Show static placeholder content since GeoServer backend not available

**Key elements preserved from frozen v3.2.1:**
- NDA acceptance gate (localStorage)
- 11 monitoring panels with candidate summary
- Discrepancy categories, ward/ULB breakdown
- "AI proposes, ULB verifies" tone
- All v3.2.1 layer metadata and documentation links

**Known limitations (until GeoServer restored):**
- Interactive map will not load (no WMS/WFS data)
- Candidate counts show "..." placeholders
- Dashboard shows reference content and documentation links

**Next steps:**
1. Deploy to GitHub Pages as replacement for showcase redirect
2. Department can view the dashboard structure and documentation
3. Full functionality restored when GeoServer back online

**Files:**
- `index.html` - Dashboard HTML with NDA gate
- `styles.css` - Original styles (optional, embedded in HTML above)
- `README.md` - This file

**Access:** `https://ongolepoc.nebulacloud.ai/`
**Deadline:** December 23, 2026