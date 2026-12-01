```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Agentic AI Disaster Assessment &amp; Response Map Dashboard</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
  <script src="https://unpkg.com/lucide@0.460.0/dist/umd/lucide.min.js"></script>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600&display=swap');
    :root {
      --bg: #0B132B;
      --surface: #111C38;
      --accent: #10B981;
      --accent-hover: #059669;
      --text: #F8FAFC;
      --border: #1E325C;
    }
    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      background-color: var(--bg);
      color: var(--text);
    }
    .mono { font-family: 'JetBrains Mono', monospace; }
    .leaflet-container {
      background: #0F172A;
      font-family: 'Inter', sans-serif;
    }
    .leaflet-popup-content-wrapper {
      background: #111C38;
      color: #F8FAFC;
      border: 1px solid #243B6B;
      border-radius: 10px;
      box-shadow: 0 8px 24px rgba(15, 23, 42, 0.12);
    }
    .leaflet-popup-tip { background: #111C38; }
    .leaflet-popup-close-button { color: #CBD5E1 !important; }
    button:focus-visible, input:focus-visible, select:focus-visible, textarea:focus-visible, label:focus-visible, tr:focus-visible, a:focus-visible {
      outline: 2px solid #10B981;
      outline-offset: 2px;
    }
    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: #0B132B; }
    ::-webkit-scrollbar-thumb { background: #243B6B; border-radius: 3px; }
  </style>
</head>
<body class="min-h-screen flex flex-col bg-[#0B132B] text-slate-100">

  <!-- Skip Navigation Link -->
  <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-2 focus:left-2 focus:z-[1300] focus:px-4 focus:py-2 focus:rounded-lg focus:bg-[#059669] focus:text-white focus:text-xs focus:font-semibold">
    Skip to main disaster command workspace
  </a>

  <!-- Compact Top Header (Always Visible Above Map) -->
  <header class="bg-[#111C38] border-b border-[#1E325C] px-4 py-2.5 sticky top-0 z-[1100] shadow-sm" role="banner">
    <div class="max-w-[1600px] mx-auto flex flex-wrap items-center justify-between gap-2.5">
      <!-- Brand + Compact Pill Page Tabs -->
      <div class="flex flex-wrap items-center gap-2.5">
        <div class="flex items-center gap-2">
          <div class="w-8 h-8 rounded-lg bg-[#059669] flex items-center justify-center text-white shrink-0" aria-hidden="true">
            <i data-lucide="radar" class="w-4 h-4"></i>
          </div>
          <div>
            <h1 class="text-sm font-semibold text-slate-100 leading-tight">Agentic AI Disaster Command</h1>
            <p class="text-[11px] text-slate-300 leading-tight">ISRO EO · NavIC SPS + GPS · Chennai City</p>
          </div>
        </div>

        <!-- Pill Tabs (Existing + New Distinct Operational Pages) -->
        <div class="inline-flex flex-wrap items-center rounded-full bg-[#0D1630] p-1 border border-[#1E325C] gap-0.5" role="tablist" aria-label="Command center pages">
          <button id="tab-dispatch" data-tab="dispatch" role="tab" aria-selected="true" aria-controls="panel-dispatch" type="button" class="tab-btn px-3 py-1 rounded-full text-xs font-semibold bg-[#059669] text-white transition">Priority &amp; Dispatch</button>
          <button id="tab-detections" data-tab="detections" role="tab" aria-selected="false" aria-controls="panel-detections" tabindex="-1" type="button" class="tab-btn px-3 py-1 rounded-full text-xs font-medium text-slate-200 hover:text-slate-100 transition">Detections Log</button>
          <button id="tab-incidents" data-tab="incidents" role="tab" aria-selected="false" aria-controls="panel-incidents" tabindex="-1" type="button" class="tab-btn px-3 py-1 rounded-full text-xs font-medium text-slate-200 hover:text-slate-100 transition">Incidents</button>
          <button id="tab-resources" data-tab="resources" role="tab" aria-selected="false" aria-controls="page-resources" tabindex="-1" type="button" class="tab-btn px-3 py-1 rounded-full text-xs font-medium text-slate-200 hover:text-slate-100 transition">Resources</button>
          <button id="tab-comms" data-tab="comms" role="tab" aria-selected="false" aria-controls="page-comms" tabindex="-1" type="button" class="tab-btn px-3 py-1 rounded-full text-xs font-medium text-slate-200 hover:text-slate-100 transition">Comms</button>
          <button id="tab-triage" data-tab="triage" role="tab" aria-selected="false" aria-controls="page-triage" tabindex="-1" type="button" class="tab-btn px-3 py-1 rounded-full text-xs font-medium text-slate-200 hover:text-slate-100 transition">Triage / Logs</button>
        </div>
      </div>

      <!-- Compact Map Utility Controls -->
      <nav class="flex flex-wrap items-center gap-2" aria-label="Map controls">
        <div class="inline-flex rounded-full bg-[#0D1630] p-0.5 border border-[#1E325C]" role="group" aria-label="Basemap layer">
          <button id="btnBasemapStreet" type="button" aria-pressed="true" class="px-2.5 py-1 text-xs font-medium rounded-full bg-[#059669] text-white transition">Street</button>
          <button id="btnBasemapSat" type="button" aria-pressed="false" class="px-2.5 py-1 text-xs font-medium rounded-full text-slate-200 hover:text-slate-100 transition">Satellite</button>
        </div>

        <button id="btnToggleFlood" type="button" aria-pressed="true" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg text-xs font-medium bg-emerald-500/15 text-emerald-300 border border-emerald-500/40 hover:bg-emerald-500/25 transition">
          <i data-lucide="waves" class="w-3.5 h-3.5 text-emerald-400" aria-hidden="true"></i>
          <span id="floodToggleLabel">Bridge Flooded: ON</span>
        </button>
      </nav>
    </div>
  </header>

  <!-- Live Status Toast -->
  <div id="toast" role="status" aria-live="polite" aria-atomic="true" class="fixed bottom-5 right-5 z-[1200] hidden max-w-sm bg-[#0D1630] border border-emerald-500/50 text-emerald-100 px-4 py-2.5 rounded-lg shadow-lg text-xs font-medium"></div>

  <!-- Operational KPI Strip -->
  <section class="max-w-[1600px] w-full mx-auto px-4 pt-4" aria-label="Operational summary metrics">
    <div class="grid grid-cols-2 lg:grid-cols-4 gap-3">
      <div class="bg-[#111C38] border border-[#1E325C] rounded-xl px-4 py-3">
        <div class="text-xs font-medium text-slate-300">Georeferenced Detections</div>
        <div class="mt-1 flex items-baseline justify-between">
          <span id="kpiDetections" class="text-xl font-bold text-slate-100 mono">0</span>
          <span id="kpiPeople" class="text-xs text-emerald-300 font-semibold">0 people</span>
        </div>
      </div>
      <button id="btnOpenFloodAlerts" type="button" class="text-left bg-[#111C38] hover:bg-[#162447] border border-emerald-500/40 hover:border-emerald-400 rounded-xl px-4 py-3 transition cursor-pointer group">
        <div class="flex items-center justify-between gap-2">
          <span class="inline-flex items-center gap-1.5 text-xs font-semibold text-emerald-300">
            <i data-lucide="bell-ring" class="w-3.5 h-3.5 text-emerald-400" aria-hidden="true"></i>
            <span>Flood Notifications</span>
          </span>
          <span id="kpiFloodBadge" class="mono text-[10px] font-semibold px-2 py-0.5 rounded-full bg-rose-500/20 text-rose-300 border border-rose-500/40">0 ACTIVE</span>
        </div>
        <div class="mt-1.5 flex items-baseline justify-between">
          <span id="kpiFloodSummary" class="text-base font-bold text-slate-100">View Flooded Areas</span>
          <span class="text-xs text-emerald-400 font-medium group-hover:translate-x-0.5 transition">Open &rarr;</span>
        </div>
      </button>
      <div class="bg-[#111C38] border border-[#1E325C] rounded-xl px-4 py-3">
        <div class="text-xs font-medium text-slate-300">Road Network Status</div>
        <div class="mt-1 flex items-baseline justify-between">
          <span id="kpiPruned" class="text-xl font-bold text-emerald-400 mono">0 blocked</span>
          <span id="kpiIsolated" class="text-xs text-slate-300 font-medium">0 isolated</span>
        </div>
      </div>
      <div class="bg-[#111C38] border border-[#1E325C] rounded-xl px-4 py-3">
        <div class="text-xs font-medium text-slate-300">Active Dispatch Orders</div>
        <div class="mt-1 flex items-baseline justify-between">
          <span id="kpiDispatched" class="text-xl font-bold text-slate-100 mono">0 / 0</span>
          <span id="kpiApproved" class="text-xs text-slate-300 font-medium">0 approved</span>
        </div>
      </div>
    </div>
  </section>

  <!-- Main Multi-Page Container -->
  <main id="main-content" class="max-w-[1600px] w-full mx-auto px-4 py-4 flex-1">

    <!-- ===================================================================== -->
    <!-- MAP-ENABLED PAGES: Priority & Dispatch | Detections Log | Incidents    -->
    <!-- ===================================================================== -->
    <div id="page-map-workspace" class="grid grid-cols-1 lg:grid-cols-12 gap-4">

      <!-- Left: Live Chennai Map (7 cols) -->
      <section class="lg:col-span-7 flex flex-col gap-3" aria-label="Geospatial map and filters">
        <div class="bg-[#111C38] border border-[#1E325C] rounded-xl px-3 py-2.5 flex flex-wrap items-center justify-between gap-2">
          <div class="flex flex-wrap items-center gap-1.5" id="classFilters" role="group" aria-label="Filter detections by object class">
            <span class="text-xs font-medium text-slate-300 mr-1">Class:</span>
            <button data-class="all" type="button" aria-pressed="true" class="filter-cls px-2.5 py-1 rounded-full text-xs font-semibold bg-[#059669] text-white">All</button>
            <button data-class="person" type="button" aria-pressed="false" class="filter-cls px-2.5 py-1 rounded-full text-xs font-medium bg-[#0D1630] text-slate-200 hover:bg-[#1E325C] border border-[#1E325C]">Person</button>
            <button data-class="building" type="button" aria-pressed="false" class="filter-cls px-2.5 py-1 rounded-full text-xs font-medium bg-[#0D1630] text-slate-200 hover:bg-[#1E325C] border border-[#1E325C]">Building</button>
            <button data-class="flooded_road" type="button" aria-pressed="false" class="filter-cls px-2.5 py-1 rounded-full text-xs font-medium bg-[#0D1630] text-slate-200 hover:bg-[#1E325C] border border-[#1E325C]">Flooded Road</button>
            <button data-class="vehicle" type="button" aria-pressed="false" class="filter-cls px-2.5 py-1 rounded-full text-xs font-medium bg-[#0D1630] text-slate-200 hover:bg-[#1E325C] border border-[#1E325C]">Vehicle</button>
          </div>

          <div class="flex flex-wrap items-center gap-3 text-xs text-slate-200 font-medium">
            <label class="inline-flex items-center gap-1.5 cursor-pointer">
              <input id="chkErrorRings" type="checkbox" checked class="accent-[#10B981] rounded" />
              <span>Error Rings</span>
            </label>
            <label class="inline-flex items-center gap-1.5 cursor-pointer">
              <input id="chkRoutes" type="checkbox" checked class="accent-[#10B981] rounded" />
              <span>Routes</span>
            </label>
            <label class="inline-flex items-center gap-1.5 cursor-pointer" title="Enable mouse-wheel map zooming (or hold Ctrl + scroll)">
              <input id="chkWheelZoom" type="checkbox" class="accent-[#10B981] rounded" />
              <span>Wheel Zoom</span>
            </label>
            <button id="btnResetView" type="button" class="px-2.5 py-1 rounded-lg bg-[#111C38] hover:bg-[#0D1630] text-slate-100 border border-[#2A4275] transition">Recenter</button>
          </div>
        </div>

        <div class="bg-[#111C38] border border-[#1E325C] rounded-xl overflow-hidden relative" style="isolation: isolate; z-index: 1;">
          <div id="map" role="region" aria-label="Interactive Chennai City disaster map" style="height: 540px; width: 100%;"></div>

          <div class="px-3.5 py-2.5 bg-[#111C38] border-t border-[#1E325C] flex flex-wrap items-center gap-x-4 gap-y-1 text-xs text-slate-200 font-medium" aria-label="Map legend">
            <span class="inline-flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full bg-rose-600" aria-hidden="true"></span>Destroyed / SOS</span>
            <span class="inline-flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full bg-[#059669]" aria-hidden="true"></span>Major</span>
            <span class="inline-flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full bg-amber-500" aria-hidden="true"></span>Minor</span>
            <span class="inline-flex items-center gap-1.5"><span class="w-4 h-0.5 bg-emerald-600" aria-hidden="true"></span>Passable Route</span>
            <span class="inline-flex items-center gap-1.5"><span class="w-4 h-0.5 border-t-2 border-dashed border-rose-600" aria-hidden="true"></span>Blocked Edge</span>
            <span class="inline-flex items-center gap-1.5"><span class="w-4 h-0.5 border-t-2 border-dashed border-sky-600" aria-hidden="true"></span>Waterborne Dispatch</span>
          </div>
        </div>
      </section>

      <!-- Right: Active Map-Synced Panel (5 cols) -->
      <aside class="lg:col-span-5 bg-[#111C38] border border-[#1E325C] rounded-xl flex flex-col overflow-hidden" aria-label="Active operational panel">
        <div class="px-4 py-3 border-b border-[#1E325C] bg-[#0D1630] flex items-center justify-between">
          <h2 id="activePanelHeading" class="text-xs font-semibold uppercase tracking-wider text-slate-200">Priority &amp; Dispatch</h2>
          <span id="activePanelMeta" class="mono text-[11px] text-slate-300">5-Agent State Synced</span>
        </div>

        <!-- Existing Tab 1: Priority & Dispatch (Unchanged) -->
        <div id="panel-dispatch" role="tabpanel" aria-labelledby="tab-dispatch" class="tab-panel p-4 space-y-3 overflow-y-auto max-h-[590px]"></div>

        <!-- Existing Tab 2: Detections Log (Unchanged) -->
        <div id="panel-detections" role="tabpanel" aria-labelledby="tab-detections" class="tab-panel hidden p-4 overflow-y-auto max-h-[590px]">
          <div class="mb-3">
            <label for="searchDetections" class="sr-only">Filter detections by ID, class, or sector</label>
            <input id="searchDetections" type="text" placeholder="Filter by ID, class, or sector..." class="w-full px-3 py-2 text-xs rounded-lg bg-[#0D1630] border border-[#2A4275] text-slate-100 placeholder-slate-400 focus:outline-none focus:border-[#10B981]" />
          </div>
          <div class="overflow-x-auto">
            <table class="w-full text-left text-xs">
              <thead class="text-slate-300 border-b border-[#1E325C]">
                <tr>
                  <th scope="col" class="py-2 pr-2 font-semibold">ID / Class</th>
                  <th scope="col" class="py-2 pr-2 font-semibold">Severity</th>
                  <th scope="col" class="py-2 pr-2 font-semibold">Coords</th>
                  <th scope="col" class="py-2 text-right font-semibold">Err</th>
                </tr>
              </thead>
              <tbody id="detectionsTableBody" class="divide-y divide-[#1E325C]"></tbody>
            </table>
          </div>
        </div>

        <!-- NEW Tab 3 (Map-Synced Page): Incidents (SOS & Citizen Reports) -->
        <div id="panel-incidents" role="tabpanel" aria-labelledby="tab-incidents" class="tab-panel hidden p-4 space-y-3 overflow-y-auto max-h-[590px]">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div class="flex items-center gap-1.5">
              <label for="incidentSort" class="text-xs font-medium text-slate-300">Sort:</label>
              <select id="incidentSort" class="text-xs rounded-lg border border-[#2A4275] bg-[#0D1630] px-2.5 py-1 text-slate-100">
                <option value="severity">Severity (Critical First)</option>
                <option value="proximity">Proximity to Chennai Central</option>
              </select>
            </div>
            <button id="btnToggleSosForm" type="button" class="px-2.5 py-1 rounded-lg text-xs font-semibold bg-[#059669] hover:bg-[#047857] text-white transition">+ Log SOS Call</button>
          </div>

          <form id="sosForm" class="hidden bg-[#0D1630] border border-[#1E325C] rounded-xl p-3 space-y-2">
            <div class="grid grid-cols-2 gap-2">
              <div>
                <label for="sosCaller" class="block text-[11px] font-medium text-slate-300 mb-0.5">Caller / Source</label>
                <input id="sosCaller" type="text" required placeholder="e.g., Citizen SOS #108" class="w-full px-2.5 py-1.5 text-xs rounded-lg bg-[#111C38] border border-[#2A4275]" />
              </div>
              <div>
                <label for="sosZone" class="block text-[11px] font-medium text-slate-300 mb-0.5">Chennai Zone</label>
                <select id="sosZone" class="w-full px-2.5 py-1.5 text-xs rounded-lg bg-[#111C38] border border-[#2A4275]">
                  <option value="VELACHERY">Velachery (12.9758, 80.2205)</option>
                  <option value="ADYAR">Adyar (13.0041, 80.2570)</option>
                  <option value="SAIDAPET">Saidapet (13.0224, 80.2204)</option>
                  <option value="GUINDY">Guindy (13.0081, 80.2194)</option>
                </select>
              </div>
            </div>
            <div class="grid grid-cols-2 gap-2">
              <div>
                <label for="sosSeverity" class="block text-[11px] font-medium text-slate-300 mb-0.5">Severity</label>
                <select id="sosSeverity" class="w-full px-2.5 py-1.5 text-xs rounded-lg bg-[#111C38] border border-[#2A4275]">
                  <option value="CRITICAL">CRITICAL</option>
                  <option value="HIGH">HIGH</option>
                  <option value="MODERATE">MODERATE</option>
                </select>
              </div>
              <div>
                <label for="sosSummary" class="block text-[11px] font-medium text-slate-300 mb-0.5">Situation Summary</label>
                <input id="sosSummary" type="text" required placeholder="e.g., 4 residents trapped on 1st floor" class="w-full px-2.5 py-1.5 text-xs rounded-lg bg-[#111C38] border border-[#2A4275]" />
              </div>
            </div>
            <div class="flex justify-end gap-2 pt-1">
              <button id="btnCancelSos" type="button" class="px-2.5 py-1 rounded-lg text-xs font-medium bg-[#111C38] border border-[#2A4275] text-slate-200">Cancel</button>
              <button type="submit" class="px-3 py-1 rounded-lg text-xs font-semibold bg-[#059669] text-white">Add to Queue</button>
            </div>
          </form>

          <div id="incidentsList" class="space-y-2.5"></div>
        </div>
      </aside>
    </div>

    <!-- ===================================================================== -->
    <!-- SEPARATE PAGE: Flood Notifications & Flooded Areas                     -->
    <!-- ===================================================================== -->
    <section id="page-flood-alerts" aria-label="Flooded areas and notifications" class="full-page hidden space-y-4">
      <div class="bg-[#111C38] border border-[#1E325C] rounded-xl p-4 flex flex-wrap items-center justify-between gap-3">
        <div>
          <div class="inline-flex items-center gap-2">
            <i data-lucide="waves" class="w-4 h-4 text-emerald-400" aria-hidden="true"></i>
            <h2 class="text-base font-semibold text-slate-100">Flooded Areas &amp; Active Waterlogging Alerts</h2>
          </div>
          <p class="text-xs text-slate-300 mt-0.5">Live Chennai City flood zones detected via UAV/SAR fusion and citizen SOS reports. Click any zone to inspect it on the command map.</p>
        </div>
        <div class="flex items-center gap-2">
          <span id="floodPageCountBadge" class="mono text-xs font-semibold px-2.5 py-1 rounded-full bg-rose-500/20 text-rose-300 border border-rose-500/40">0 Flooded Zones</span>
          <button id="btnBackFromFlood" type="button" class="px-3 py-1.5 rounded-lg text-xs font-semibold bg-[#059669] hover:bg-[#047857] text-white transition">&larr; Back to Map</button>
        </div>
      </div>

      <div id="floodAlertsGrid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4"></div>
    </section>

    <!-- ===================================================================== -->
    <!-- SEPARATE PAGE: Resources (Inventory, Shelters, Personnel)              -->
    <!-- ===================================================================== -->
    <section id="page-resources" role="tabpanel" aria-labelledby="tab-resources" class="full-page hidden space-y-4">
      <div class="bg-[#111C38] border border-[#1E325C] rounded-xl p-4 flex flex-wrap items-center justify-between gap-3">
        <div>
          <h2 class="text-base font-semibold text-slate-100">Resource Inventory &amp; Shelter Capacity</h2>
          <p class="text-xs text-slate-300">Real-time tracking of ambulances, rescue boats, medical kits, relief shelter beds, and Chennai response personnel.</p>
        </div>
        <div class="flex flex-wrap items-center gap-1.5" id="resourceCategoryFilters" role="group" aria-label="Filter inventory by category">
          <button data-cat="all" type="button" class="res-cat-btn px-3 py-1 rounded-full text-xs font-semibold bg-[#059669] text-white">All</button>
          <button data-cat="Fleet" type="button" class="res-cat-btn px-3 py-1 rounded-full text-xs font-medium bg-[#0D1630] text-slate-200 border border-[#1E325C]">Fleet</button>
          <button data-cat="Medical" type="button" class="res-cat-btn px-3 py-1 rounded-full text-xs font-medium bg-[#0D1630] text-slate-200 border border-[#1E325C]">Medical</button>
          <button data-cat="Shelters" type="button" class="res-cat-btn px-3 py-1 rounded-full text-xs font-medium bg-[#0D1630] text-slate-200 border border-[#1E325C]">Shelters</button>
          <button data-cat="Personnel" type="button" class="res-cat-btn px-3 py-1 rounded-full text-xs font-medium bg-[#0D1630] text-slate-200 border border-[#1E325C]">Personnel</button>
        </div>
      </div>

      <div id="resourcesGrid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4"></div>
    </section>

    <!-- ===================================================================== -->
    <!-- SEPARATE PAGE: Comms (PTT Radio, Team Channels, Public Broadcast)      -->
    <!-- ===================================================================== -->
    <section id="page-comms" role="tabpanel" aria-labelledby="tab-comms" class="full-page hidden grid grid-cols-1 lg:grid-cols-12 gap-4">
      <!-- Left: PTT & Channels (4 cols) -->
      <div class="lg:col-span-4 space-y-4">
        <div class="bg-[#111C38] border border-[#1E325C] rounded-xl p-4 space-y-3">
          <div class="flex items-center justify-between">
            <h2 class="text-sm font-semibold text-slate-100">Direct Push-to-Talk (PTT)</h2>
            <span id="pttStatusBadge" class="mono text-[11px] font-semibold px-2 py-0.5 rounded-full bg-[#0D1630] text-slate-200 border border-[#1E325C]">STANDBY</span>
          </div>
          <p class="text-xs text-slate-300">Active frequency: <span id="pttActiveChannel" class="mono font-semibold text-slate-100">CH-1 · NDRF Rescue Alpha</span></p>
          <button id="btnPttToggle" type="button" aria-pressed="false" class="w-full py-4 rounded-xl border-2 border-dashed border-[#2A4275] bg-[#0D1630] hover:border-[#10B981] text-sm font-semibold text-slate-100 flex items-center justify-center gap-2 transition">
            <i data-lucide="mic" class="w-4 h-4 text-emerald-400" aria-hidden="true"></i>
            <span id="pttBtnLabel">Press to Transmit (PTT)</span>
          </button>
        </div>

        <div class="bg-[#111C38] border border-[#1E325C] rounded-xl p-4 space-y-2">
          <h3 class="text-xs font-semibold uppercase tracking-wider text-slate-300">Team Channels</h3>
          <div id="channelList" class="space-y-1.5"></div>
        </div>
      </div>

      <!-- Center: Live Team Channel Log (4 cols) -->
      <div class="lg:col-span-4 bg-[#111C38] border border-[#1E325C] rounded-xl flex flex-col overflow-hidden">
        <div class="px-4 py-3 border-b border-[#1E325C] bg-[#0D1630] flex items-center justify-between">
          <h2 id="commsChannelTitle" class="text-xs font-semibold uppercase tracking-wider text-slate-200">CH-1 · NDRF Rescue Alpha</h2>
          <span class="mono text-[11px] text-emerald-400 font-semibold">ENCRYPTED</span>
        </div>
        <div id="channelMessages" class="p-4 space-y-2.5 flex-1 overflow-y-auto max-h-[380px]"></div>
        <form id="channelMsgForm" class="p-3 border-t border-[#1E325C] bg-[#0D1630] flex gap-2">
          <label for="channelMsgInput" class="sr-only">Send message to active team channel</label>
          <input id="channelMsgInput" type="text" required placeholder="Type tactical dispatch update..." class="flex-1 px-3 py-1.5 text-xs rounded-lg bg-[#111C38] border border-[#2A4275] text-slate-100" />
          <button type="submit" class="px-3 py-1.5 rounded-lg text-xs font-semibold bg-[#059669] hover:bg-[#047857] text-white">Send</button>
        </form>
      </div>

      <!-- Right: Public Alert Broadcast (4 cols) -->
      <div class="lg:col-span-4 bg-[#111C38] border border-[#1E325C] rounded-xl p-4 space-y-3">
        <div>
          <h2 class="text-sm font-semibold text-slate-100">Public Alert Broadcast</h2>
          <p class="text-xs text-slate-300">Issue geo-targeted SMS / CAP warnings to Chennai wards.</p>
        </div>
        <form id="broadcastForm" class="space-y-2.5">
          <div>
            <label for="alertTargetZone" class="block text-xs font-medium text-slate-200 mb-1">Target Zone</label>
            <select id="alertTargetZone" class="w-full px-3 py-1.5 text-xs rounded-lg bg-[#0D1630] border border-[#2A4275]">
              <option value="Velachery & Pallikaranai">Velachery &amp; Pallikaranai</option>
              <option value="Adyar & Saidapet Basin">Adyar &amp; Saidapet Basin</option>
              <option value="All Greater Chennai Wards">All Greater Chennai Wards</option>
            </select>
          </div>
          <div>
            <label for="alertLevel" class="block text-xs font-medium text-slate-200 mb-1">Alert Level</label>
            <select id="alertLevel" class="w-full px-3 py-1.5 text-xs rounded-lg bg-[#0D1630] border border-[#2A4275]">
              <option value="EVACUATION">EVACUATION ORDER</option>
              <option value="WARNING">FLOOD WARNING</option>
              <option value="ADVISORY">SHELTER ADVISORY</option>
            </select>
          </div>
          <div>
            <label for="alertMessage" class="block text-xs font-medium text-slate-200 mb-1">Broadcast Message</label>
            <textarea id="alertMessage" rows="3" required placeholder="e.g., Velachery Main Rd flooded. Move to upper floors or nearest relief camp." class="w-full px-3 py-2 text-xs rounded-lg bg-[#0D1630] border border-[#2A4275]"></textarea>
          </div>
          <button type="submit" class="w-full py-2 rounded-lg text-xs font-semibold bg-[#059669] hover:bg-[#047857] text-white transition">Issue Public Broadcast</button>
        </form>
        <div class="pt-2 border-t border-[#1E325C] space-y-2">
          <h3 class="text-xs font-semibold uppercase tracking-wider text-slate-300">Recent Broadcasts</h3>
          <div id="broadcastHistory" class="space-y-2 max-h-[180px] overflow-y-auto"></div>
        </div>
      </div>
    </section>

    <!-- ===================================================================== -->
    <!-- SEPARATE PAGE: Triage / Logs (Patient Intake, Missing Persons, Handoff)-->
    <!-- ===================================================================== -->
    <section id="page-triage" role="tabpanel" aria-labelledby="tab-triage" class="full-page hidden grid grid-cols-1 lg:grid-cols-12 gap-4">
      <!-- Column 1: Patient Intake & START Triage (4 cols) -->
      <div class="lg:col-span-4 bg-[#111C38] border border-[#1E325C] rounded-xl p-4 space-y-3">
        <div>
          <h2 class="text-sm font-semibold text-slate-100">Patient Intake &amp; START Triage</h2>
          <p class="text-xs text-slate-300">Log field casualties and route to Rajiv Gandhi Govt Hospital.</p>
        </div>
        <form id="patientForm" class="space-y-2">
          <div class="grid grid-cols-2 gap-2">
            <div>
              <label for="ptName" class="block text-[11px] font-medium text-slate-200 mb-0.5">Patient Name / Tag</label>
              <input id="ptName" type="text" required placeholder="e.g., Patient #CH-14" class="w-full px-2.5 py-1.5 text-xs rounded-lg bg-[#0D1630] border border-[#2A4275]" />
            </div>
            <div>
              <label for="ptTag" class="block text-[11px] font-medium text-slate-200 mb-0.5">Triage Tag</label>
              <select id="ptTag" class="w-full px-2.5 py-1.5 text-xs rounded-lg bg-[#0D1630] border border-[#2A4275]">
                <option value="IMMEDIATE">IMMEDIATE (Red)</option>
                <option value="DELAYED">DELAYED (Yellow)</option>
                <option value="MINOR">MINOR (Green)</option>
              </select>
            </div>
          </div>
          <div>
            <label for="ptNotes" class="block text-[11px] font-medium text-slate-200 mb-0.5">Condition / Sector</label>
            <input id="ptNotes" type="text" required placeholder="e.g., Hypothermia & laceration · Velachery" class="w-full px-2.5 py-1.5 text-xs rounded-lg bg-[#0D1630] border border-[#2A4275]" />
          </div>
          <button type="submit" class="w-full py-1.5 rounded-lg text-xs font-semibold bg-[#059669] hover:bg-[#047857] text-white">Record Patient Intake</button>
        </form>
        <div id="patientList" class="space-y-2 pt-2 border-t border-[#1E325C] max-h-[320px] overflow-y-auto"></div>
      </div>

      <!-- Column 2: Missing-Person Registry (4 cols) -->
      <div class="lg:col-span-4 bg-[#111C38] border border-[#1E325C] rounded-xl p-4 space-y-3">
        <div>
          <h2 class="text-sm font-semibold text-slate-100">Missing-Person Registry</h2>
          <p class="text-xs text-slate-300">Track reported missing residents and update reunification status.</p>
        </div>
        <form id="missingForm" class="space-y-2">
          <div class="grid grid-cols-2 gap-2">
            <div>
              <label for="mpName" class="block text-[11px] font-medium text-slate-200 mb-0.5">Full Name &amp; Age</label>
              <input id="mpName" type="text" required placeholder="e.g., Karthik S., 34" class="w-full px-2.5 py-1.5 text-xs rounded-lg bg-[#0D1630] border border-[#2A4275]" />
            </div>
            <div>
              <label for="mpZone" class="block text-[11px] font-medium text-slate-200 mb-0.5">Last Seen Zone</label>
              <input id="mpZone" type="text" required placeholder="e.g., Velachery Bus Stand" class="w-full px-2.5 py-1.5 text-xs rounded-lg bg-[#0D1630] border border-[#2A4275]" />
            </div>
          </div>
          <button type="submit" class="w-full py-1.5 rounded-lg text-xs font-semibold bg-[#059669] hover:bg-[#047857] text-white">Register Missing Person</button>
        </form>
        <div id="missingList" class="space-y-2 pt-2 border-t border-[#1E325C] max-h-[340px] overflow-y-auto"></div>
      </div>

      <!-- Column 3: Shift Handoff Report (4 cols) -->
      <div class="lg:col-span-4 bg-[#111C38] border border-[#1E325C] rounded-xl p-4 flex flex-col space-y-3">
        <div class="flex items-center justify-between">
          <div>
            <h2 class="text-sm font-semibold text-slate-100">Shift Handoff Report</h2>
            <p class="text-xs text-slate-300">Auto-synced live summary for incoming Incident Commander.</p>
          </div>
          <button id="btnCopyHandoff" type="button" class="px-2.5 py-1.5 rounded-lg text-xs font-semibold bg-[#059669] hover:bg-[#047857] text-white">Copy</button>
        </div>
        <pre id="handoffPreview" class="mono text-[11px] leading-relaxed bg-[#0D1630] border border-[#1E325C] rounded-xl p-3 text-slate-100 whitespace-pre-wrap flex-1 overflow-y-auto"></pre>
        <div>
          <label for="handoffNotes" class="block text-[11px] font-medium text-slate-200 mb-1">Commander Handoff Remarks</label>
          <textarea id="handoffNotes" rows="2" placeholder="Add priority instructions for next shift..." class="w-full px-2.5 py-1.5 text-xs rounded-lg bg-[#0D1630] border border-[#2A4275]"></textarea>
        </div>
      </div>
    </section>

  </main>

  <script>
    (() => {
      "use strict";

      // -----------------------------------------------------------------------
      // Chennai City Grounded Data & State
      // -----------------------------------------------------------------------
      const CHENNAI_BOUNDS = L.latLngBounds([12.844, 80.000], [13.295, 80.3575]);
      const DEFAULT_VIEW = { lat: 13.0300, lon: 80.2480, zoom: 12 };

      const ZONE_COORDS = {
        VELACHERY: { lat: 12.9758, lon: 80.2205 },
        ADYAR:     { lat: 13.00405, lon: 80.25703 },
        SAIDAPET:  { lat: 13.02243, lon: 80.22039 },
        GUINDY:    { lat: 13.0081, lon: 80.2194 }
      };

      const INITIAL_GEOJSON = {
        type: "FeatureCollection",
        features: [
          { type: "Feature", id: "det_uav02_000418", geometry: { type: "Point", coordinates: [80.2205, 12.9758, 7.0] }, properties: { timestamp_utc: "2026-12-01T03:45:12Z", object_class: "person", damage_level: "major", confidence: 0.92, pos_error_est_m: 4.2, sector_id: "VELACHERY" } },
          { type: "Feature", id: "det_uav02_000419", geometry: { type: "Point", coordinates: [80.2220, 12.9772, 7.2] }, properties: { timestamp_utc: "2026-12-01T03:45:13Z", object_class: "person", damage_level: "major", confidence: 0.89, pos_error_est_m: 4.5, sector_id: "VELACHERY" } },
          { type: "Feature", id: "det_uav02_000420", geometry: { type: "Point", coordinates: [80.2192, 12.9746, 7.5] }, properties: { timestamp_utc: "2026-12-01T03:45:14Z", object_class: "building", damage_level: "destroyed", confidence: 0.95, pos_error_est_m: 3.8, sector_id: "VELACHERY" } },
          { type: "Feature", id: "det_uav02_000421", geometry: { type: "Point", coordinates: [80.2200, 12.9920, 6.4] }, properties: { timestamp_utc: "2026-12-01T03:45:15Z", object_class: "flooded_road", damage_level: "major", confidence: 0.91, pos_error_est_m: 4.1, sector_id: "VELACHERY" } },
          { type: "Feature", id: "det_uav01_000105", geometry: { type: "Point", coordinates: [80.25703, 13.00405, 6.8] }, properties: { timestamp_utc: "2026-12-01T03:44:50Z", object_class: "building", damage_level: "major", confidence: 0.88, pos_error_est_m: 3.9, sector_id: "ADYAR" } },
          { type: "Feature", id: "det_uav01_000106", geometry: { type: "Point", coordinates: [80.2555, 13.0052, 7.0] }, properties: { timestamp_utc: "2026-12-01T03:44:52Z", object_class: "vehicle", damage_level: "minor", confidence: 0.86, pos_error_est_m: 4.0, sector_id: "ADYAR" } }
        ]
      };

      const ROAD_GRAPH = {
        nodes: {
          DEPOT_CENTRAL:  { name: "Chennai Central Staging", lat: 13.0878, lon: 80.2785 },
          HOSP_RGGGH:     { name: "Rajiv Gandhi Govt Hospital", lat: 13.08187, lon: 80.27670 },
          SAIDAPET_JCT:   { name: "Saidapet Adyar Crossing", lat: 13.02243, lon: 80.22039 },
          GUINDY_JCT:     { name: "Guindy Industrial Node", lat: 13.0081, lon: 80.2194 },
          ADYAR_NODE:     { name: "Adyar Basin Sector", lat: 13.00405, lon: 80.25703 },
          VELACHERY_NODE: { name: "Velachery Flood Sector", lat: 12.9758, lon: 80.2205 }
        },
        edges: [
          { id: "E_ANNA_SALAI", u: "DEPOT_CENTRAL", v: "SAIDAPET_JCT", travel_min: 14.0 },
          { id: "E_SAIDAPET_GUINDY", u: "SAIDAPET_JCT", v: "GUINDY_JCT", travel_min: 5.0 },
          { id: "E_VELACHERY_RD", u: "GUINDY_JCT", v: "VELACHERY_NODE", travel_min: 8.5 },
          { id: "E_SARDAR_PATEL", u: "GUINDY_JCT", v: "ADYAR_NODE", travel_min: 9.0 },
          { id: "E_MARINA_CORRIDOR", u: "DEPOT_CENTRAL", v: "ADYAR_NODE", travel_min: 15.0 }
        ]
      };

      const SATELLITE_CONTEXT = {
        VELACHERY: { major_damage_buildings: 12, destroyed_buildings: 3, estimated_population: 920 },
        ADYAR:     { major_damage_buildings: 4, destroyed_buildings: 0, estimated_population: 540 }
      };

      const CRITICAL_FACILITIES = [
        { name: "Rajiv Gandhi Govt General Hospital", type: "Hospital", lat: 13.08187, lon: 80.27670 },
        { name: "Chennai Central NDRF Staging", type: "Depot", lat: 13.0878, lon: 80.2785 }
      ];

      const AVAILABLE_RESOURCES = [
        { unit_id: "BOAT-02", type: "NDRF Rescue Boat", mode: "water", depot_node: "GUINDY_JCT", speed_kmh: 22 },
        { unit_id: "AMB-07",  type: "Trauma Ambulance", mode: "road",  depot_node: "DEPOT_CENTRAL", speed_kmh: 35 }
      ];

      const SEVERITY_COLORS = { destroyed: "#e11d48", major: "#EA580C", minor: "#d97706", none: "#0284c7" };
      const TAB_TITLES = { dispatch: "Priority & Dispatch", detections: "Detections Log", incidents: "Incoming SOS & Citizen Reports" };

      const state = {
        geojson: JSON.parse(JSON.stringify(INITIAL_GEOJSON)),
        bridgeFlooded: true,
        activeClassFilter: "all",
        searchQuery: "",
        showErrorRings: true,
        showRoutes: true,
        basemap: "street",
        activeTab: "dispatch",
        approvedSectors: {},
        agentResult: null,
        // Incidents Page State
        incidentSort: "severity",
        incidents: [
          { id: "SOS-401", caller: "Citizen SOS #108", zone: "VELACHERY", lat: 12.9765, lon: 80.2212, severity: "CRITICAL", verified: true, summary: "6 residents stranded on terrace; water level rising above 1.4 m.", time: "09:12 IST" },
          { id: "SOS-402", caller: "Ward Volunteer", zone: "SAIDAPET", lat: 13.02243, lon: 80.22039, severity: "HIGH", verified: true, summary: "Adyar bridge approach partially submerged; elderly evacuation needed.", time: "09:18 IST" },
          { id: "SOS-403", caller: "Citizen App Report", zone: "ADYAR", lat: 13.0045, lon: 80.2562, severity: "MODERATE", verified: false, summary: "Fallen transformer pole blocking feeder lane near Adyar depot.", time: "09:24 IST" }
        ],
        // Resources Page State
        resourceCatFilter: "all",
        inventory: [
          { id: "INV-1", name: "Trauma Ambulances", category: "Fleet", hub: "Chennai Central Staging", available: 6, total: 8, unit: "vehicles" },
          { id: "INV-2", name: "NDRF Inflatable Rescue Boats", category: "Fleet", hub: "Guindy Industrial Node", available: 4, total: 6, unit: "boats" },
          { id: "INV-3", name: "Emergency Medical & Trauma Kits", category: "Medical", hub: "Rajiv Gandhi Govt Hospital", available: 42, total: 60, unit: "kits" },
          { id: "INV-4", name: "Relief Shelter Beds (Velachery School)", category: "Shelters", hub: "Velachery Zone 13", available: 85, total: 140, unit: "beds" },
          { id: "INV-5", name: "Relief Shelter Beds (Adyar Community Hall)", category: "Shelters", hub: "Adyar Zone 13", available: 64, total: 100, unit: "beds" },
          { id: "INV-6", name: "NDRF & SDRF Field Personnel", category: "Personnel", hub: "Greater Chennai EOC", available: 38, total: 50, unit: "responders" }
        ],
        // Comms Page State
        pttActive: false,
        activeChannelId: "ch1",
        channels: [
          { id: "ch1", name: "CH-1 · NDRF Rescue Alpha", members: 14, messages: [
            { sender: "BOAT-02 Lead", time: "09:15", text: "Launched from Guindy staging; navigating flooded Velachery Main Rd." },
            { sender: "EOC Dispatch", time: "09:17", text: "Copy BOAT-02. Prioritize SOS-401 terrace evacuation (6 civilians)." }
          ]},
          { id: "ch2", name: "CH-2 · Medical & Trauma Ops", members: 9, messages: [
            { sender: "RGGGH Triage", time: "09:10", text: "12 trauma beds prepped; ambulance bay clear via Poonamallee High Rd." }
          ]},
          { id: "ch3", name: "CH-3 · UAV & Satellite Desk", members: 6, messages: [
            { sender: "UAV-02 Pilot", time: "09:14", text: "GeoJSON stream synced; mean positional error holding at 4.08 m." }
          ]}
        ],
        broadcasts: [
          { zone: "Velachery & Pallikaranai", level: "WARNING", time: "09:05 IST", text: "Heavy waterlogging on Velachery Main Rd. Avoid road travel; rescue boats active." }
        ],
        // Triage / Logs Page State
        patients: [
          { id: "PT-101", name: "Lakshmi N. (62)", tag: "IMMEDIATE", notes: "Severe hypothermia, extracted from Velachery Sector", time: "09:19 IST" },
          { id: "PT-102", name: "Arun K. (29)", tag: "MINOR", notes: "Ankle sprain during evacuation, Adyar", time: "09:22 IST" }
        ],
        missingPersons: [
          { id: "MP-201", name: "Suresh Babu, 48", zone: "Velachery 100ft Rd", status: "MISSING" },
          { id: "MP-202", name: "Meena R., 19", zone: "Saidapet Bridge", status: "LOCATED" }
        ],
        handoffRemarks: "Maintain waterborne priority on Velachery until E_VELACHERY_RD drainage clears."
      };

      // -----------------------------------------------------------------------
      // Pure Utility & Security Helpers
      // -----------------------------------------------------------------------
      function escapeHtml(val) {
        return String(val ?? "")
          .replace(/&/g, "&amp;")
          .replace(/</g, "&lt;")
          .replace(/>/g, "&gt;")
          .replace(/"/g, "&quot;")
          .replace(/'/g, "&#39;");
      }

      function haversineM(lat1, lon1, lat2, lon2) {
        const R = 6371008.8;
        const toRad = d => (d * Math.PI) / 180;
        const dLat = toRad(lat2 - lat1);
        const dLon = toRad(lon2 - lon1);
        const a = Math.sin(dLat / 2) ** 2 + Math.cos(toRad(lat1)) * Math.cos(toRad(lat2)) * Math.sin(dLon / 2) ** 2;
        return 2 * R * Math.asin(Math.min(1, Math.sqrt(a)));
      }

      function pointToSegmentDistM(pLat, pLon, aLat, aLon, bLat, bLon) {
        const midLat = (aLat + bLat) / 2;
        const midLon = (aLon + bLon) / 2;
        return Math.min(
          haversineM(pLat, pLon, midLat, midLon),
          haversineM(pLat, pLon, aLat, aLon),
          haversineM(pLat, pLon, bLat, bLon)
        );
      }

      let toastTimer = null;
      function showToast(msg) {
        const el = document.getElementById("toast");
        el.textContent = msg;
        el.classList.remove("hidden");
        clearTimeout(toastTimer);
        toastTimer = setTimeout(() => el.classList.add("hidden"), 3200);
      }

      function nowIstLabel() {
        const d = new Date();
        return `${String(d.getHours()).padStart(2, "0")}:${String(d.getMinutes()).padStart(2, "0")} IST`;
      }

      // -----------------------------------------------------------------------
      // Five-Agent Decision Engine
      // -----------------------------------------------------------------------
      function evaluateFiveAgentWorkflow(geojsonInput, bridgeFlooded) {
        const features = (geojsonInput.features || []).filter(f => !(!bridgeFlooded && f.id === "det_uav02_000421"));
        const fused = {};
        features.forEach(f => {
          const p = f.properties || {};
          const coords = (f.geometry && f.geometry.coordinates) || [];
          const lon = Number(coords[0]), lat = Number(coords[1]);
          if (!Number.isFinite(lon) || !Number.isFinite(lat)) return;
          const sec = String(p.sector_id || "VELACHERY");
          if (!fused[sec]) fused[sec] = { sector_id: sec, detections: [], counts: {}, ids: [] };
          const rec = {
            id: String(f.id),
            object_class: String(p.object_class || "unknown"),
            damage_level: String(p.damage_level || "minor"),
            confidence: Number(p.confidence ?? 0.85),
            pos_error_est_m: Number(p.pos_error_est_m ?? 4.0),
            lon, lat, sector_id: sec
          };
          fused[sec].detections.push(rec);
          fused[sec].ids.push(rec.id);
          fused[sec].counts[rec.object_class] = (fused[sec].counts[rec.object_class] || 0) + 1;
        });

        Object.values(fused).forEach(s => {
          const n = s.detections.length || 1;
          s.centroid_lat = s.detections.reduce((a, d) => a + d.lat, 0) / n;
          s.centroid_lon = s.detections.reduce((a, d) => a + d.lon, 0) / n;
        });

        const dmgW = { none: 0, minor: 1, major: 2, destroyed: 3 };
        const damages = {};
        Object.entries(fused).forEach(([sec, info]) => {
          const sat = SATELLITE_CONTEXT[sec] || { major_damage_buildings: 1, destroyed_buildings: 0, estimated_population: 250 };
          const people = info.counts.person || 0;
          const uavSevere = info.detections.filter(d => d.object_class === "building" && (d.damage_level === "major" || d.damage_level === "destroyed")).length;
          const avgDmg = info.detections.reduce((a, d) => a + (dmgW[d.damage_level] || 0), 0) / Math.max(info.detections.length, 1);
          const nearbyFac = CRITICAL_FACILITIES.filter(fac => haversineM(info.centroid_lat, info.centroid_lon, fac.lat, fac.lon) <= 1500);
          damages[sec] = { people, severeStructures: uavSevere + sat.major_damage_buildings + sat.destroyed_buildings, floodMarkers: info.counts.flooded_road || 0, avgDmg, estimatedPop: sat.estimated_population, nearbyFacilities: nearbyFac };
        });

        const hazards = Object.values(fused).flatMap(i => i.detections).filter(d => d.object_class === "flooded_road" || d.object_class === "debris");
        const prunedEdges = [], passableEdges = [], adj = {};
        Object.keys(ROAD_GRAPH.nodes).forEach(k => { adj[k] = []; });

        ROAD_GRAPH.edges.forEach(e => {
          const a = ROAD_GRAPH.nodes[e.u], b = ROAD_GRAPH.nodes[e.v];
          const blocker = hazards.find(h => pointToSegmentDistM(h.lat, h.lon, a.lat, a.lon, b.lat, b.lon) <= 450);
          if (blocker) prunedEdges.push({ ...e, blocked_by: blocker.id });
          else {
            passableEdges.push(e);
            adj[e.u].push({ to: e.v, w: e.travel_min });
            adj[e.v].push({ to: e.u, w: e.travel_min });
          }
        });

        function shortestPath(start, goal) {
          const dist = { [start]: 0 }, prev = {}, visited = new Set(), nodes = Object.keys(adj);
          while (visited.size < nodes.length) {
            let u = null, best = Infinity;
            nodes.forEach(n => { if (!visited.has(n) && (dist[n] ?? Infinity) < best) { best = dist[n]; u = n; } });
            if (!u || u === goal) break;
            visited.add(u);
            (adj[u] || []).forEach(({ to, w }) => { const alt = dist[u] + w; if (alt < (dist[to] ?? Infinity)) { dist[to] = alt; prev[to] = u; } });
          }
          if (dist[goal] === undefined) return null;
          const path = []; let cur = goal;
          while (cur) { path.unshift(cur); cur = prev[cur]; }
          return { eta: dist[goal], path };
        }

        const access = {};
        Object.entries(fused).forEach(([sec, info]) => {
          const targetNode = Object.keys(ROAD_GRAPH.nodes).reduce((best, nid) => {
            const n = ROAD_GRAPH.nodes[nid];
            const d = haversineM(info.centroid_lat, info.centroid_lon, n.lat, n.lon);
            return d < best.d ? { id: nid, d } : best;
          }, { id: "VELACHERY_NODE", d: Infinity }).id;
          const solved = shortestPath("DEPOT_CENTRAL", targetNode);
          access[sec] = { targetNode, roadAccessible: Boolean(solved), roadIsolated: !solved, roadRoute: solved };
        });

        const queue = Object.entries(damages).map(([sec, d]) => {
          const acc = access[sec];
          const life = Math.min(40, d.people * 12);
          const struct = Math.min(25, (d.avgDmg / 3) * 15 + d.severeStructures * 2);
          const iso = acc.roadIsolated ? 20 : Math.min(10, d.floodMarkers * 5);
          const fac = Math.min(15, d.nearbyFacilities.length * 6 + Math.min(5, d.estimatedPop / 200));
          const score = Number((life + struct + iso + fac).toFixed(1));
          const tier = score >= 70 ? "CRITICAL" : score >= 45 ? "HIGH" : score >= 25 ? "MODERATE" : "LOW";
          return { sector_id: sec, urgency_score: score, priority_tier: tier, breakdown: { life: +life.toFixed(1), struct: +struct.toFixed(1), iso: +iso.toFixed(1), fac: +fac.toFixed(1) }, evidence_ids: fused[sec].ids };
        }).sort((a, b) => b.urgency_score - a.urgency_score);
        queue.forEach((q, idx) => { q.rank = idx + 1; });

        const usedUnits = new Set();
        const dispatchPlan = queue.map(item => {
          const sec = item.sector_id, acc = access[sec], dmg = damages[sec];
          let bestUnit = null, bestEta = Infinity, routeNodes = [];
          AVAILABLE_RESOURCES.forEach(u => {
            if (usedUnits.has(u.unit_id)) return;
            if (acc.roadIsolated && u.mode === "road") return;
            let eta, nodes;
            if (u.mode === "road") {
              if (!acc.roadRoute) return;
              eta = acc.roadRoute.eta; nodes = acc.roadRoute.path;
            } else {
              const dNode = ROAD_GRAPH.nodes[u.depot_node], tNode = ROAD_GRAPH.nodes[acc.targetNode];
              const km = haversineM(dNode.lat, dNode.lon, tNode.lat, tNode.lon) / 1000;
              eta = Number(((km / u.speed_kmh) * 60 + 4.0).toFixed(1));
              nodes = [u.depot_node, acc.targetNode];
            }
            if (eta < bestEta) { bestEta = eta; bestUnit = u; routeNodes = nodes; }
          });
          if (bestUnit) usedUnits.add(bestUnit.unit_id);
          return {
            ...item,
            assigned_unit: bestUnit ? bestUnit.unit_id : "UNASSIGNED",
            unit_type: bestUnit ? bestUnit.type : "Escalate to SEOC",
            mode: bestUnit ? bestUnit.mode : "none",
            eta_min: bestUnit ? bestEta : null,
            route_nodes: routeNodes,
            rationale: bestUnit
              ? `${dmg.people} person detection(s), ${dmg.severeStructures} severe structures. ${acc.roadIsolated ? "Road severed by flooding; waterborne unit dispatched." : "Passable road route verified (" + routeNodes.join(" → ") + ")."}`
              : "No compatible unit available; escalate for mutual aid."
          };
        });

        const allDets = Object.values(fused).flatMap(s => s.detections);
        const meanPosErr = allDets.length ? allDets.reduce((a, d) => a + d.pos_error_est_m, 0) / allDets.length : 0;
        return { allDets, meanPosErr, prunedEdges, passableEdges, access, dispatchPlan };
      }

      // -----------------------------------------------------------------------
      // Leaflet Chennai City Map
      // -----------------------------------------------------------------------
      const map = L.map("map", {
        zoomControl: true,
        scrollWheelZoom: false,
        minZoom: 11,
        maxZoom: 18,
        maxBounds: CHENNAI_BOUNDS,
        maxBoundsViscosity: 0.85,
        zoomSnap: 0.25,
        zoomDelta: 0.5,
        wheelPxPerZoomLevel: 140,
        wheelDebounceTime: 40,
        inertia: true,
        inertiaDeceleration: 2400,
        zoomAnimation: true,
        fadeAnimation: true
      }).setView([DEFAULT_VIEW.lat, DEFAULT_VIEW.lon], DEFAULT_VIEW.zoom);

      document.getElementById("map").addEventListener("wheel", e => {
        if (e.ctrlKey || e.metaKey) {
          e.preventDefault();
          map.setZoom(map.getZoom() + (e.deltaY < 0 ? 0.5 : -0.5), { animate: true });
        }
      }, { passive: false });

      const tileStreet = L.tileLayer("https://services.arcgisonline.com/ArcGIS/rest/services/World_Street_Map/MapServer/tile/{z}/{y}/{x}", { attribution: "Tiles &copy; Esri World Street Map", maxZoom: 18, keepBuffer: 4, updateWhenIdle: false });
      const tileSat = L.tileLayer("https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}", { attribution: "Tiles &copy; Esri World Imagery", maxZoom: 18, keepBuffer: 4, updateWhenIdle: false });
      tileStreet.addTo(map);

      const layerDetections = L.layerGroup().addTo(map);
      const layerErrorRings = L.layerGroup().addTo(map);
      const layerRoutes = L.layerGroup().addTo(map);
      const layerFacilities = L.layerGroup().addTo(map);
      const layerIncidents = L.layerGroup().addTo(map);
      const markerById = {};
      const incidentMarkerById = {};

      function renderMap() {
        layerDetections.clearLayers();
        layerErrorRings.clearLayers();
        layerRoutes.clearLayers();
        layerFacilities.clearLayers();
        layerIncidents.clearLayers();
        Object.keys(markerById).forEach(k => delete markerById[k]);
        Object.keys(incidentMarkerById).forEach(k => delete incidentMarkerById[k]);

        const { allDets, prunedEdges, passableEdges, dispatchPlan } = state.agentResult;

        CRITICAL_FACILITIES.forEach(fac => {
          const color = fac.type === "Hospital" ? "#059669" : "#0F172A";
          L.circleMarker([fac.lat, fac.lon], { radius: 9, color: "#FFFFFF", weight: 2.5, fillColor: color, fillOpacity: 1 })
            .bindPopup(`<div class="text-xs"><div class="font-semibold text-slate-100">${escapeHtml(fac.name)}</div><div class="text-slate-300 mt-0.5">${escapeHtml(fac.type)} · ${fac.lat.toFixed(5)}, ${fac.lon.toFixed(5)}</div></div>`)
            .addTo(layerFacilities);
        });

        if (state.showRoutes) {
          passableEdges.forEach(e => {
            const a = ROAD_GRAPH.nodes[e.u], b = ROAD_GRAPH.nodes[e.v];
            L.polyline([[a.lat, a.lon], [b.lat, b.lon]], { color: "#059669", weight: 4, opacity: 0.9 })
              .bindPopup(`<div class="text-xs text-slate-100"><strong>${escapeHtml(e.id)}</strong> (Passable)<br/>Est. travel: ${Number(e.travel_min).toFixed(1)} min</div>`)
              .addTo(layerRoutes);
          });
          prunedEdges.forEach(e => {
            const a = ROAD_GRAPH.nodes[e.u], b = ROAD_GRAPH.nodes[e.v];
            L.polyline([[a.lat, a.lon], [b.lat, b.lon]], { color: "#e11d48", weight: 4, dashArray: "8, 8", opacity: 0.95 })
              .bindPopup(`<div class="text-xs text-rose-400"><strong>${escapeHtml(e.id)} — BLOCKED</strong><br/>Pruned by: ${escapeHtml(e.blocked_by)}</div>`)
              .addTo(layerRoutes);
          });
          dispatchPlan.forEach(order => {
            if (order.mode === "water" && order.route_nodes.length === 2) {
              const a = ROAD_GRAPH.nodes[order.route_nodes[0]], b = ROAD_GRAPH.nodes[order.route_nodes[1]];
              L.polyline([[a.lat, a.lon], [b.lat, b.lon]], { color: "#0284c7", weight: 3.5, dashArray: "5, 7", opacity: 0.95 })
                .bindPopup(`<div class="text-xs text-sky-300"><strong>${escapeHtml(order.assigned_unit)}</strong> (${escapeHtml(order.unit_type)})<br/>Target: ${escapeHtml(order.sector_id)} · ETA ${Number(order.eta_min).toFixed(1)} min</div>`)
                .addTo(layerRoutes);
            }
          });
        }

        allDets.forEach(d => {
          if (state.activeClassFilter !== "all" && d.object_class !== state.activeClassFilter) return;
          const col = SEVERITY_COLORS[d.damage_level] || "#0284c7";
          if (state.showErrorRings) {
            L.circle([d.lat, d.lon], { radius: Math.max(d.pos_error_est_m * 4, 14), color: col, weight: 1.5, fillColor: col, fillOpacity: 0.16 }).addTo(layerErrorRings);
          }
          const marker = L.circleMarker([d.lat, d.lon], { radius: 7, color: "#FFFFFF", weight: 2, fillColor: col, fillOpacity: 1 })
            .bindPopup(`<div class="text-xs space-y-1 text-slate-100"><div class="font-semibold">${escapeHtml(d.id)}</div><div>Class: <span class="font-semibold text-emerald-400">${escapeHtml(d.object_class)}</span> · Severity: <span class="font-semibold">${escapeHtml(d.damage_level)}</span></div><div class="mono text-slate-200">${d.lat.toFixed(5)}, ${d.lon.toFixed(5)}</div></div>`)
            .addTo(layerDetections);
          markerById[d.id] = marker;
        });

        // Plot SOS Incidents on Map
        state.incidents.forEach(inc => {
          const m = L.circleMarker([inc.lat, inc.lon], {
            radius: inc.severity === "CRITICAL" ? 9 : 7,
            color: "#FFFFFF",
            weight: 2.5,
            fillColor: inc.severity === "CRITICAL" ? "#e11d48" : "#EA580C",
            fillOpacity: 0.95
          })
            .bindPopup(`<div class="text-xs space-y-1 text-slate-100"><div class="font-semibold text-rose-400">${escapeHtml(inc.id)} · ${escapeHtml(inc.severity)}</div><div class="font-medium">${escapeHtml(inc.caller)} (${escapeHtml(inc.zone)})</div><div>${escapeHtml(inc.summary)}</div></div>`)
            .addTo(layerIncidents);
          incidentMarkerById[inc.id] = m;
        });
      }

      // -----------------------------------------------------------------------
      // Renderers for All 6 Pages
      // -----------------------------------------------------------------------
      function renderDetectionsTable() {
        const q = state.searchQuery.trim().toLowerCase();
        const filtered = state.agentResult.allDets.filter(d =>
          !q || d.id.toLowerCase().includes(q) || d.object_class.toLowerCase().includes(q) || d.sector_id.toLowerCase().includes(q)
        );
        const tbody = document.getElementById("detectionsTableBody");
        tbody.innerHTML = filtered.map(d => `
          <tr data-det-id="${escapeHtml(d.id)}" tabindex="0" role="button" class="det-row cursor-pointer hover:bg-emerald-500/10 transition">
            <td class="py-2.5 pr-2"><div class="font-semibold text-slate-100">${escapeHtml(d.object_class)}</div><div class="mono text-[11px] text-slate-300">${escapeHtml(d.id)}</div></td>
            <td class="py-2.5 pr-2"><span class="px-2 py-0.5 rounded-full text-[11px] font-semibold bg-[#0D1630] text-slate-100 border border-[#1E325C]">${escapeHtml(d.damage_level)}</span></td>
            <td class="py-2.5 pr-2 mono text-[11px] text-slate-200">${d.lat.toFixed(4)}, ${d.lon.toFixed(4)}</td>
            <td class="py-2.5 text-right mono text-[11px] font-semibold text-emerald-400">&plusmn;${d.pos_error_est_m.toFixed(1)}m</td>
          </tr>
        `).join("");
        tbody.querySelectorAll(".det-row").forEach(row => {
          const go = () => { const m = markerById[row.getAttribute("data-det-id")]; if (m) { map.setView(m.getLatLng(), 15, { animate: true }); m.openPopup(); } };
          row.addEventListener("click", go);
          row.addEventListener("keydown", e => { if (e.key === "Enter" || e.key === " ") { e.preventDefault(); go(); } });
        });
      }

      function renderIncidents() {
        const sevRank = { CRITICAL: 0, HIGH: 1, MODERATE: 2 };
        const sorted = [...state.incidents].map(inc => ({
          ...inc,
          distKm: +(haversineM(13.0878, 80.2785, inc.lat, inc.lon) / 1000).toFixed(1)
        })).sort((a, b) => state.incidentSort === "proximity" ? a.distKm - b.distKm : sevRank[a.severity] - sevRank[b.severity]);

        const list = document.getElementById("incidentsList");
        list.innerHTML = sorted.map(inc => {
          const badge = inc.severity === "CRITICAL" ? "bg-rose-500/20 text-rose-300 border-rose-500/40" : inc.severity === "HIGH" ? "bg-emerald-500/15 text-emerald-300 border-emerald-500/30" : "bg-amber-500/20 text-amber-300 border-amber-500/40";
          return `
            <article class="bg-[#0D1630] border border-[#1E325C] rounded-xl p-3 space-y-2">
              <div class="flex items-center justify-between gap-2">
                <div class="flex items-center gap-1.5">
                  <span class="mono text-xs font-bold text-slate-100">${escapeHtml(inc.id)}</span>
                  <span class="text-[11px] px-2 py-0.5 rounded-full border font-semibold ${badge}">${escapeHtml(inc.severity)}</span>
                  ${inc.verified ? '<span class="text-[11px] px-1.5 py-0.5 rounded bg-emerald-500/15 text-emerald-300 border border-emerald-500/40 font-medium">Verified</span>' : '<span class="text-[11px] px-1.5 py-0.5 rounded bg-[#0D1630] text-slate-300 border border-[#1E325C]">Unverified</span>'}
                </div>
                <span class="mono text-[11px] text-slate-300">${inc.distKm} km · ${escapeHtml(inc.time)}</span>
              </div>
              <p class="text-xs text-slate-200">${escapeHtml(inc.summary)}</p>
              <div class="flex items-center justify-between pt-1.5 border-t border-[#1E325C]">
                <span class="text-[11px] text-slate-300 font-medium">${escapeHtml(inc.caller)} · ${escapeHtml(inc.zone)}</span>
                <div class="flex items-center gap-1.5">
                  <button data-locate="${escapeHtml(inc.id)}" type="button" class="inc-locate px-2 py-1 rounded-md text-[11px] font-medium bg-[#111C38] border border-[#2A4275] text-slate-100 hover:bg-[#0D1630]">Locate</button>
                  <button data-verify="${escapeHtml(inc.id)}" type="button" class="inc-verify px-2.5 py-1 rounded-md text-[11px] font-semibold ${inc.verified ? "bg-emerald-500/15 text-emerald-300 border border-emerald-500/40" : "bg-[#059669] text-white hover:bg-[#047857]"}">${inc.verified ? "Verified ✓" : "Verify"}</button>
                </div>
              </div>
            </article>
          `;
        }).join("");

        list.querySelectorAll(".inc-locate").forEach(btn => {
          btn.addEventListener("click", () => {
            const m = incidentMarkerById[btn.getAttribute("data-locate")];
            if (m) { map.setView(m.getLatLng(), 14.5, { animate: true }); m.openPopup(); }
          });
        });
        list.querySelectorAll(".inc-verify").forEach(btn => {
          btn.addEventListener("click", () => {
            const target = state.incidents.find(i => i.id === btn.getAttribute("data-verify"));
            if (target) {
              target.verified = !target.verified;
              renderIncidents();
              renderHandoff();
              showToast(`${target.id} marked as ${target.verified ? "verified" : "unverified"}.`);
            }
          });
        });
      }

      function renderResources() {
        const grid = document.getElementById("resourcesGrid");
        const items = state.inventory.filter(it => state.resourceCatFilter === "all" || it.category === state.resourceCatFilter);
        grid.innerHTML = items.map(it => {
          const pct = Math.round((it.available / Math.max(it.total, 1)) * 100);
          const barColor = pct <= 35 ? "bg-rose-600" : pct <= 60 ? "bg-[#059669]" : "bg-emerald-600";
          return `
            <article class="bg-[#111C38] border border-[#1E325C] rounded-xl p-4 space-y-3">
              <div class="flex items-start justify-between gap-2">
                <div>
                  <span class="text-[11px] font-semibold px-2 py-0.5 rounded-full bg-[#0D1630] text-slate-200 border border-[#1E325C]">${escapeHtml(it.category)}</span>
                  <h3 class="text-sm font-semibold text-slate-100 mt-1.5">${escapeHtml(it.name)}</h3>
                  <p class="text-xs text-slate-300">${escapeHtml(it.hub)}</p>
                </div>
                <span class="mono text-base font-bold text-slate-100">${it.available}/${it.total}</span>
              </div>
              <div class="w-full h-2 bg-[#0D1630] rounded-full overflow-hidden border border-[#1E325C]">
                <div class="h-full ${barColor} rounded-full transition-all" style="width: ${pct}%"></div>
              </div>
              <div class="flex items-center justify-between pt-1">
                <span class="text-xs text-slate-300">${pct}% available (${escapeHtml(it.unit)})</span>
                <div class="flex items-center gap-1.5">
                  <button data-res-dec="${escapeHtml(it.id)}" type="button" class="res-dec px-2.5 py-1 rounded-lg text-xs font-semibold bg-[#0D1630] hover:bg-[#1E325C] border border-[#2A4275] text-slate-100">- Deploy</button>
                  <button data-res-inc="${escapeHtml(it.id)}" type="button" class="res-inc px-2.5 py-1 rounded-lg text-xs font-semibold bg-[#059669] hover:bg-[#047857] text-white">+ Return</button>
                </div>
              </div>
            </article>
          `;
        }).join("");

        grid.querySelectorAll(".res-dec").forEach(btn => {
          btn.addEventListener("click", () => {
            const item = state.inventory.find(i => i.id === btn.getAttribute("data-res-dec"));
            if (item && item.available > 0) { item.available -= 1; renderResources(); renderHandoff(); showToast(`Deployed 1 unit from ${item.name}.`); }
          });
        });
        grid.querySelectorAll(".res-inc").forEach(btn => {
          btn.addEventListener("click", () => {
            const item = state.inventory.find(i => i.id === btn.getAttribute("data-res-inc"));
            if (item && item.available < item.total) { item.available += 1; renderResources(); renderHandoff(); showToast(`Returned 1 unit to ${item.name}.`); }
          });
        });
      }

      function renderComms() {
        const ch = state.channels.find(c => c.id === state.activeChannelId) || state.channels[0];
        document.getElementById("pttActiveChannel").textContent = ch.name;
        document.getElementById("commsChannelTitle").textContent = ch.name;

        const chList = document.getElementById("channelList");
        chList.innerHTML = state.channels.map(c => `
          <button data-ch="${escapeHtml(c.id)}" type="button" class="ch-btn w-full text-left px-3 py-2 rounded-lg text-xs font-medium border flex items-center justify-between transition ${
            c.id === ch.id ? "bg-emerald-500/15 border-emerald-500/40 text-emerald-300 font-semibold" : "bg-[#0D1630] border-[#1E325C] text-slate-200 hover:bg-[#0D1630]"
          }">
            <span>${escapeHtml(c.name)}</span>
            <span class="mono text-[11px]">${c.members} online</span>
          </button>
        `).join("");
        chList.querySelectorAll(".ch-btn").forEach(b => {
          b.addEventListener("click", () => { state.activeChannelId = b.getAttribute("data-ch"); renderComms(); });
        });

        document.getElementById("channelMessages").innerHTML = ch.messages.map(m => `
          <div class="bg-[#0D1630] border border-[#1E325C] rounded-lg p-2.5">
            <div class="flex items-center justify-between text-[11px] mb-0.5">
              <span class="font-semibold text-slate-100">${escapeHtml(m.sender)}</span>
              <span class="mono text-slate-400">${escapeHtml(m.time)}</span>
            </div>
            <p class="text-xs text-slate-200">${escapeHtml(m.text)}</p>
          </div>
        `).join("");

        document.getElementById("broadcastHistory").innerHTML = state.broadcasts.map(b => `
          <div class="bg-emerald-500/10 border border-emerald-500/30 rounded-lg p-2.5 text-xs">
            <div class="flex items-center justify-between font-semibold text-emerald-300">
              <span>${escapeHtml(b.level)} · ${escapeHtml(b.zone)}</span>
              <span class="mono text-[11px]">${escapeHtml(b.time)}</span>
            </div>
            <p class="text-slate-200 mt-1">${escapeHtml(b.text)}</p>
          </div>
        `).join("");
      }

      function renderHandoff() {
        const res = state.agentResult;
        const openSos = state.incidents.length;
        const missingOpen = state.missingPersons.filter(m => m.status === "MISSING").length;
        const immPatients = state.patients.filter(p => p.tag === "IMMEDIATE").length;
        const remarks = state.handoffRemarks || "None";
        document.getElementById("handoffPreview").textContent =
`CHENNAI EOC — SHIFT HANDOFF REPORT (${nowIstLabel()})
------------------------------------------------
Active Priority #1:  ${res.dispatchPlan[0] ? res.dispatchPlan[0].sector_id + " (" + res.dispatchPlan[0].priority_tier + ", " + res.dispatchPlan[0].assigned_unit + ")" : "None"}
Blocked Road Edges:  ${res.prunedEdges.length} (${res.prunedEdges.map(e => e.id).join(", ") || "None"})
GNSS Constellation:  NavIC SPS + GPS (NMEA 0183)
Mean Georef Error:   ${res.meanPosErr.toFixed(2)} m (< 10 m target)
Active SOS Reports:  ${openSos} (${state.incidents.filter(i => i.verified).length} verified)
Triage Casualties:   ${state.patients.length} logged (${immPatients} IMMEDIATE)
Missing Persons:     ${missingOpen} unresolved / ${state.missingPersons.length} total
Commander Remarks:   ${remarks}`;
      }

      function renderTriage() {
        document.getElementById("patientList").innerHTML = state.patients.map(p => {
          const style = p.tag === "IMMEDIATE" ? "bg-rose-500/20 text-rose-300 border-rose-500/40" : p.tag === "DELAYED" ? "bg-amber-500/20 text-amber-300 border-amber-500/40" : "bg-emerald-500/15 text-emerald-300 border-emerald-500/40";
          return `
            <div class="bg-[#0D1630] border border-[#1E325C] rounded-lg p-2.5 text-xs">
              <div class="flex items-center justify-between">
                <span class="font-semibold text-slate-100">${escapeHtml(p.name)}</span>
                <span class="px-2 py-0.5 rounded-full text-[10px] font-semibold border ${style}">${escapeHtml(p.tag)}</span>
              </div>
              <p class="text-slate-300 mt-1">${escapeHtml(p.notes)} · <span class="mono">${escapeHtml(p.time)}</span></p>
            </div>
          `;
        }).join("");

        const mpList = document.getElementById("missingList");
        mpList.innerHTML = state.missingPersons.map(m => `
          <div class="bg-[#0D1630] border border-[#1E325C] rounded-lg p-2.5 text-xs flex items-center justify-between gap-2">
            <div>
              <div class="font-semibold text-slate-100">${escapeHtml(m.name)}</div>
              <div class="text-slate-300">Last seen: ${escapeHtml(m.zone)}</div>
            </div>
            <button data-mp="${escapeHtml(m.id)}" type="button" class="mp-toggle px-2.5 py-1 rounded-md text-[11px] font-semibold border ${
              m.status === "LOCATED" ? "bg-emerald-50 text-emerald-800 border-emerald-300" : "bg-emerald-500/15 text-emerald-300 border-emerald-500/40"
            }">${escapeHtml(m.status)}</button>
          </div>
        `).join("");
        mpList.querySelectorAll(".mp-toggle").forEach(btn => {
          btn.addEventListener("click", () => {
            const person = state.missingPersons.find(m => m.id === btn.getAttribute("data-mp"));
            if (person) {
              person.status = person.status === "MISSING" ? "LOCATED" : "MISSING";
              renderTriage();
              renderHandoff();
              showToast(`${person.name} updated to ${person.status}.`);
            }
          });
        });

        document.getElementById("handoffNotes").value = state.handoffRemarks;
        renderHandoff();
      }

      function getFloodedAreas() {
        return [
          {
            id: "FL-01",
            area: "Velachery Main Rd & Pallikaranai",
            sector: "VELACHERY",
            lat: 12.9758,
            lon: 80.2205,
            status: state.bridgeFlooded ? "SEVERELY FLOODED" : "RECEDING",
            depth: state.bridgeFlooded ? "1.4 m" : "0.2 m",
            corridor: "E_VELACHERY_RD",
            roadState: state.bridgeFlooded ? "Road Severed · Boat Only (BOAT-02)" : "Passable · Road Reopened",
            summary: state.bridgeFlooded
              ? "UAV-02 confirmed submerged carriageway and 2 stranded-person detections; NDRF Rescue Boat dispatched."
              : "Floodwater receding along Velachery Main Rd; ambulance road access restored."
          },
          {
            id: "FL-02",
            area: "Saidapet Adyar River Bridge Approach",
            sector: "SAIDAPET",
            lat: 13.02243,
            lon: 80.22039,
            status: "WATERLOGGED",
            depth: "0.7 m",
            corridor: "E_SAIDAPET_GUINDY",
            roadState: "Caution · Slow Heavy Vehicle Access",
            summary: "Verified Ward Volunteer report (SOS-402): river swell encroaching low-lying bridge approach lanes."
          },
          {
            id: "FL-03",
            area: "Adyar Basin Low-Lying Feeder Lanes",
            sector: "ADYAR",
            lat: 13.00405,
            lon: 80.25703,
            status: "MODERATE FLOODING",
            depth: "0.5 m",
            corridor: "E_MARINA_CORRIDOR",
            roadState: "Passable via Marina Corridor (AMB-07)",
            summary: "SAR flood mask and UAV-01 flagged localized waterlogging around Adyar residential streets; main arterial remains open."
          }
        ];
      }

      function renderFloodAlertsPage() {
        const areas = getFloodedAreas();
        const activeCount = areas.filter(a => a.status !== "RECEDING").length;
        const badge = document.getElementById("kpiFloodBadge");
        const summary = document.getElementById("kpiFloodSummary");
        const pageBadge = document.getElementById("floodPageCountBadge");

        badge.textContent = `${activeCount} ACTIVE`;
        summary.textContent = `${activeCount} Flooded Area${activeCount === 1 ? "" : "s"}`;
        pageBadge.textContent = `${activeCount} Active Flood Zone${activeCount === 1 ? "" : "s"}`;

        const grid = document.getElementById("floodAlertsGrid");
        grid.innerHTML = areas.map(a => {
          const isSevere = a.status === "SEVERELY FLOODED";
          const isReceding = a.status === "RECEDING";
          const pillStyle = isSevere
            ? "bg-rose-500/20 text-rose-300 border-rose-500/40"
            : isReceding
            ? "bg-emerald-500/15 text-emerald-300 border-emerald-500/40"
            : "bg-amber-500/20 text-amber-300 border-amber-500/40";
          return `
            <article class="bg-[#111C38] border border-[#1E325C] rounded-xl p-4 flex flex-col justify-between space-y-3">
              <div class="space-y-2">
                <div class="flex items-center justify-between gap-2">
                  <span class="mono text-xs font-bold text-emerald-400">${escapeHtml(a.id)} · ${escapeHtml(a.sector)}</span>
                  <span class="text-[11px] px-2 py-0.5 rounded-full border font-semibold ${pillStyle}">${escapeHtml(a.status)}</span>
                </div>
                <h3 class="text-sm font-semibold text-slate-100">${escapeHtml(a.area)}</h3>
                <p class="text-xs text-slate-300 leading-relaxed">${escapeHtml(a.summary)}</p>
              </div>
              <div class="space-y-2 pt-2 border-t border-[#1E325C]">
                <div class="grid grid-cols-2 gap-2 text-[11px] mono bg-[#0D1630] border border-[#1E325C] rounded-lg p-2">
                  <div class="text-slate-300">Depth: <span class="text-slate-100 font-semibold">${escapeHtml(a.depth)}</span></div>
                  <div class="text-slate-300">Edge: <span class="text-emerald-300 font-semibold">${escapeHtml(a.corridor)}</span></div>
                </div>
                <div class="flex items-center justify-between gap-2">
                  <span class="text-[11px] text-slate-300">${escapeHtml(a.roadState)}</span>
                  <button data-flood-lat="${a.lat}" data-flood-lon="${a.lon}" data-flood-name="${escapeHtml(a.area)}" type="button" class="flood-locate-btn shrink-0 px-2.5 py-1 rounded-lg text-xs font-semibold bg-[#059669] hover:bg-[#047857] text-white transition">View on Map</button>
                </div>
              </div>
            </article>
          `;
        }).join("");

        grid.querySelectorAll(".flood-locate-btn").forEach(btn => {
          btn.addEventListener("click", () => {
            const lat = Number(btn.getAttribute("data-flood-lat"));
            const lon = Number(btn.getAttribute("data-flood-lon"));
            const name = btn.getAttribute("data-flood-name");
            activateTab(document.getElementById("tab-dispatch"), false);
            setTimeout(() => {
              map.setView([lat, lon], 14, { animate: true });
              showToast(`Centered map on flooded zone: ${name}`);
            }, 80);
          });
        });
      }

      function renderUI() {
        const { allDets, meanPosErr, prunedEdges, dispatchPlan, access } = state.agentResult;
        document.getElementById("kpiDetections").textContent = String(allDets.length);
        document.getElementById("kpiPeople").textContent = `${allDets.filter(d => d.object_class === "person").length} person detection(s)`;
        renderFloodAlertsPage();
        document.getElementById("kpiPruned").textContent = `${prunedEdges.length} blocked`;
        document.getElementById("kpiIsolated").textContent = `${Object.values(access).filter(a => a.roadIsolated).length} isolated sector(s)`;
        document.getElementById("kpiDispatched").textContent = `${dispatchPlan.filter(d => d.assigned_unit !== "UNASSIGNED").length} / ${dispatchPlan.length}`;
        document.getElementById("kpiApproved").textContent = `${Object.values(state.approvedSectors).filter(Boolean).length} approved`;

        const dispatchPanel = document.getElementById("panel-dispatch");
        dispatchPanel.innerHTML = dispatchPlan.map(order => {
          const tierStyle = order.priority_tier === "CRITICAL" ? "bg-rose-500/20 text-rose-300 border-rose-500/40" : order.priority_tier === "HIGH" ? "bg-emerald-500/15 text-emerald-300 border-emerald-500/30" : "bg-amber-500/20 text-amber-300 border-amber-500/40";
          const isApproved = Boolean(state.approvedSectors[order.sector_id]);
          return `
            <article class="bg-[#0D1630] border border-[#1E325C] rounded-xl p-3.5 space-y-2.5">
              <div class="flex items-center justify-between gap-2">
                <div class="flex items-center gap-2">
                  <span class="mono text-xs font-bold text-slate-300">#${order.rank}</span>
                  <h3 class="text-sm font-semibold text-slate-100">${escapeHtml(order.sector_id)}</h3>
                  <span class="text-[11px] px-2 py-0.5 rounded-full border font-semibold ${tierStyle}">${escapeHtml(order.priority_tier)} · ${order.urgency_score}</span>
                </div>
                <span class="mono text-xs text-emerald-400 font-bold">${escapeHtml(order.assigned_unit)}</span>
              </div>
              <div class="grid grid-cols-4 gap-1.5 text-[11px] mono text-slate-300 bg-[#111C38] border border-[#1E325C] rounded-lg p-2">
                <div>Life: <span class="text-slate-100 font-semibold">${order.breakdown.life}/40</span></div>
                <div>Dmg: <span class="text-slate-100 font-semibold">${order.breakdown.struct}/25</span></div>
                <div>Iso: <span class="text-slate-100 font-semibold">${order.breakdown.iso}/20</span></div>
                <div>Fac: <span class="text-slate-100 font-semibold">${order.breakdown.fac}/15</span></div>
              </div>
              <p class="text-xs text-slate-200 leading-relaxed">${escapeHtml(order.rationale)}</p>
              <div class="flex items-center justify-between pt-2 border-t border-[#1E325C]">
                <div class="text-xs text-slate-200">
                  <span class="text-slate-100 font-semibold">${escapeHtml(order.unit_type)}</span>
                  ${order.eta_min !== null ? ` · ETA <span class="mono text-emerald-400 font-semibold">${order.eta_min} min</span>` : ""}
                </div>
                <button data-approve="${escapeHtml(order.sector_id)}" type="button" aria-pressed="${isApproved}" class="approve-btn px-3 py-1.5 rounded-lg text-xs font-semibold transition ${
                  isApproved ? "bg-emerald-500/15 text-emerald-300 border border-emerald-500/40" : "bg-[#059669] hover:bg-[#047857] text-white"
                }">${isApproved ? "Dispatched ✓" : "Approve Dispatch"}</button>
              </div>
            </article>
          `;
        }).join("");

        dispatchPanel.querySelectorAll(".approve-btn").forEach(btn => {
          btn.addEventListener("click", () => {
            const sec = btn.getAttribute("data-approve");
            state.approvedSectors[sec] = !state.approvedSectors[sec];
            renderUI();
            showToast(state.approvedSectors[sec] ? `Commander approved dispatch for ${sec}.` : `Dispatch hold placed on ${sec}.`);
          });
        });

        renderDetectionsTable();
        renderIncidents();
        renderResources();
        renderComms();
        renderTriage();
      }

      function recomputeAndRender() {
        state.agentResult = evaluateFiveAgentWorkflow(state.geojson, state.bridgeFlooded);
        renderMap();
        renderUI();
      }

      // -----------------------------------------------------------------------
      // Top-Header Page Switching (Preserves Map & All Operational State)
      // -----------------------------------------------------------------------
      const MAP_TABS = new Set(["dispatch", "detections", "incidents"]);
      const tabButtons = Array.from(document.querySelectorAll(".tab-btn"));

      function activateTab(btn, moveFocus = false) {
        const target = btn.getAttribute("data-tab");
        state.activeTab = target;
        tabButtons.forEach(b => {
          const active = b === btn;
          b.setAttribute("aria-selected", String(active));
          b.tabIndex = active ? 0 : -1;
          b.className = active
            ? "tab-btn px-3 py-1 rounded-full text-xs font-semibold bg-[#059669] text-white transition"
            : "tab-btn px-3 py-1 rounded-full text-xs font-medium text-slate-200 hover:text-slate-100 transition";
        });

        const mapWorkspace = document.getElementById("page-map-workspace");
        document.querySelectorAll(".full-page").forEach(el => el.classList.add("hidden"));

        if (MAP_TABS.has(target)) {
          mapWorkspace.classList.remove("hidden");
          document.getElementById("activePanelHeading").textContent = TAB_TITLES[target] || "Panel";
          document.querySelectorAll(".tab-panel").forEach(p => p.classList.add("hidden"));
          document.getElementById(`panel-${target}`).classList.remove("hidden");
          setTimeout(() => map.invalidateSize(), 50);
        } else {
          mapWorkspace.classList.add("hidden");
          document.getElementById(`page-${target}`).classList.remove("hidden");
        }
        if (moveFocus) btn.focus();
      }

      function openFloodAlertsPage() {
        state.activeTab = "flood-alerts";
        tabButtons.forEach(b => {
          b.setAttribute("aria-selected", "false");
          b.tabIndex = -1;
          b.className = "tab-btn px-3 py-1 rounded-full text-xs font-medium text-slate-200 hover:text-white transition";
        });
        document.getElementById("page-map-workspace").classList.add("hidden");
        document.querySelectorAll(".full-page").forEach(el => el.classList.add("hidden"));
        document.getElementById("page-flood-alerts").classList.remove("hidden");
      }

      document.getElementById("btnOpenFloodAlerts").addEventListener("click", openFloodAlertsPage);
      document.getElementById("btnBackFromFlood").addEventListener("click", () => {
        activateTab(document.getElementById("tab-dispatch"), false);
      });

      tabButtons.forEach((btn, idx) => {
        btn.addEventListener("click", () => activateTab(btn, false));
        btn.addEventListener("keydown", e => {
          if (e.key === "ArrowRight") { e.preventDefault(); activateTab(tabButtons[(idx + 1) % tabButtons.length], true); }
          else if (e.key === "ArrowLeft") { e.preventDefault(); activateTab(tabButtons[(idx - 1 + tabButtons.length) % tabButtons.length], true); }
        });
      });

      // -----------------------------------------------------------------------
      // Interactive Event Listeners
      // -----------------------------------------------------------------------
      function setBasemap(mode) {
        if (state.basemap === mode) return;
        state.basemap = mode;
        const isSat = mode === "satellite";
        if (isSat) { map.removeLayer(tileStreet); tileSat.addTo(map); }
        else { map.removeLayer(tileSat); tileStreet.addTo(map); }
        document.getElementById("btnBasemapSat").setAttribute("aria-pressed", String(isSat));
        document.getElementById("btnBasemapStreet").setAttribute("aria-pressed", String(!isSat));
        document.getElementById("btnBasemapSat").className = isSat ? "px-2.5 py-1 text-xs font-medium rounded-full bg-[#059669] text-white transition" : "px-2.5 py-1 text-xs font-medium rounded-full text-slate-200 hover:text-slate-100 transition";
        document.getElementById("btnBasemapStreet").className = !isSat ? "px-2.5 py-1 text-xs font-medium rounded-full bg-[#059669] text-white transition" : "px-2.5 py-1 text-xs font-medium rounded-full text-slate-200 hover:text-slate-100 transition";
      }

      document.getElementById("btnBasemapSat").addEventListener("click", () => setBasemap("satellite"));
      document.getElementById("btnBasemapStreet").addEventListener("click", () => setBasemap("street"));

      document.getElementById("btnToggleFlood").addEventListener("click", () => {
        state.bridgeFlooded = !state.bridgeFlooded;
        document.getElementById("btnToggleFlood").setAttribute("aria-pressed", String(state.bridgeFlooded));
        document.getElementById("floodToggleLabel").textContent = `Bridge Flooded: ${state.bridgeFlooded ? "ON" : "OFF"}`;
        recomputeAndRender();
        showToast(state.bridgeFlooded ? "Velachery Road flooded: BOAT-02 dispatched." : "Velachery Road cleared: road access reopened.");
      });

      document.querySelectorAll(".filter-cls").forEach(btn => {
        btn.addEventListener("click", () => {
          state.activeClassFilter = btn.getAttribute("data-class");
          document.querySelectorAll(".filter-cls").forEach(b => {
            const active = b === btn;
            b.setAttribute("aria-pressed", String(active));
            b.className = active ? "filter-cls px-2.5 py-1 rounded-full text-xs font-semibold bg-[#059669] text-white" : "filter-cls px-2.5 py-1 rounded-full text-xs font-medium bg-[#0D1630] text-slate-200 hover:bg-[#1E325C] border border-[#1E325C]";
          });
          renderMap();
        });
      });

      document.getElementById("chkErrorRings").addEventListener("change", e => { state.showErrorRings = e.target.checked; renderMap(); });
      document.getElementById("chkRoutes").addEventListener("change", e => { state.showRoutes = e.target.checked; renderMap(); });
      document.getElementById("chkWheelZoom").addEventListener("change", e => {
        if (e.target.checked) { map.scrollWheelZoom.enable(); showToast("Map wheel zoom enabled."); }
        else { map.scrollWheelZoom.disable(); showToast("Map wheel zoom locked (Ctrl+scroll still zooms)."); }
      });
      document.getElementById("btnResetView").addEventListener("click", () => map.setView([DEFAULT_VIEW.lat, DEFAULT_VIEW.lon], DEFAULT_VIEW.zoom, { animate: true }));

      let searchTimer = null;
      document.getElementById("searchDetections").addEventListener("input", e => {
        state.searchQuery = e.target.value;
        clearTimeout(searchTimer);
        searchTimer = setTimeout(renderDetectionsTable, 120);
      });

      // Incidents Page Handlers
      document.getElementById("incidentSort").addEventListener("change", e => { state.incidentSort = e.target.value; renderIncidents(); });
      document.getElementById("btnToggleSosForm").addEventListener("click", () => document.getElementById("sosForm").classList.toggle("hidden"));
      document.getElementById("btnCancelSos").addEventListener("click", () => document.getElementById("sosForm").classList.add("hidden"));
      document.getElementById("sosForm").addEventListener("submit", e => {
        e.preventDefault();
        const zone = document.getElementById("sosZone").value;
        const coords = ZONE_COORDS[zone] || ZONE_COORDS.VELACHERY;
        state.incidents.unshift({
          id: "SOS-" + (401 + state.incidents.length),
          caller: document.getElementById("sosCaller").value.trim(),
          zone, lat: coords.lat, lon: coords.lon,
          severity: document.getElementById("sosSeverity").value,
          verified: false,
          summary: document.getElementById("sosSummary").value.trim(),
          time: nowIstLabel()
        });
        e.target.reset();
        document.getElementById("sosForm").classList.add("hidden");
        renderMap();
        renderIncidents();
        renderHandoff();
        showToast("New SOS incident logged and pinned on Chennai map.");
      });

      // Resources Page Handlers
      document.querySelectorAll(".res-cat-btn").forEach(btn => {
        btn.addEventListener("click", () => {
          state.resourceCatFilter = btn.getAttribute("data-cat");
          document.querySelectorAll(".res-cat-btn").forEach(b => {
            b.className = b === btn
              ? "res-cat-btn px-3 py-1 rounded-full text-xs font-semibold bg-[#059669] text-white"
              : "res-cat-btn px-3 py-1 rounded-full text-xs font-medium bg-[#0D1630] text-slate-200 border border-[#1E325C]";
          });
          renderResources();
        });
      });

      // Comms Page Handlers
      document.getElementById("btnPttToggle").addEventListener("click", () => {
        state.pttActive = !state.pttActive;
        const btn = document.getElementById("btnPttToggle");
        const badge = document.getElementById("pttStatusBadge");
        const lbl = document.getElementById("pttBtnLabel");
        btn.setAttribute("aria-pressed", String(state.pttActive));
        if (state.pttActive) {
          btn.className = "w-full py-4 rounded-xl border-2 border-[#10B981] bg-emerald-500/15 text-sm font-semibold text-emerald-300 flex items-center justify-center gap-2 transition";
          badge.className = "mono text-[11px] font-semibold px-2 py-0.5 rounded-full bg-[#059669] text-white";
          badge.textContent = "TRANSMITTING";
          lbl.textContent = "Live on Air — Click to Release";
        } else {
          btn.className = "w-full py-4 rounded-xl border-2 border-dashed border-[#2A4275] bg-[#0D1630] hover:border-[#10B981] text-sm font-semibold text-slate-100 flex items-center justify-center gap-2 transition";
          badge.className = "mono text-[11px] font-semibold px-2 py-0.5 rounded-full bg-[#0D1630] text-slate-200 border border-[#1E325C]";
          badge.textContent = "STANDBY";
          lbl.textContent = "Press to Transmit (PTT)";
        }
      });

      document.getElementById("channelMsgForm").addEventListener("submit", e => {
        e.preventDefault();
        const input = document.getElementById("channelMsgInput");
        const text = input.value.trim();
        if (!text) return;
        const ch = state.channels.find(c => c.id === state.activeChannelId);
        if (ch) {
          ch.messages.push({ sender: "EOC Commander", time: nowIstLabel().replace(" IST", ""), text });
          input.value = "";
          renderComms();
        }
      });

      document.getElementById("broadcastForm").addEventListener("submit", e => {
        e.preventDefault();
        state.broadcasts.unshift({
          zone: document.getElementById("alertTargetZone").value,
          level: document.getElementById("alertLevel").value,
          time: nowIstLabel(),
          text: document.getElementById("alertMessage").value.trim()
        });
        e.target.reset();
        renderComms();
        showToast("Public alert broadcast issued to selected Chennai zone.");
      });

      // Triage / Logs Page Handlers
      document.getElementById("patientForm").addEventListener("submit", e => {
        e.preventDefault();
        state.patients.unshift({
          id: "PT-" + (101 + state.patients.length),
          name: document.getElementById("ptName").value.trim(),
          tag: document.getElementById("ptTag").value,
          notes: document.getElementById("ptNotes").value.trim(),
          time: nowIstLabel()
        });
        e.target.reset();
        renderTriage();
        showToast("Patient intake recorded.");
      });

      document.getElementById("missingForm").addEventListener("submit", e => {
        e.preventDefault();
        state.missingPersons.unshift({
          id: "MP-" + (201 + state.missingPersons.length),
          name: document.getElementById("mpName").value.trim(),
          zone: document.getElementById("mpZone").value.trim(),
          status: "MISSING"
        });
        e.target.reset();
        renderTriage();
        showToast("Missing-person entry added to registry.");
      });

      document.getElementById("handoffNotes").addEventListener("input", e => {
        state.handoffRemarks = e.target.value;
        renderHandoff();
      });

      document.getElementById("btnCopyHandoff").addEventListener("click", () => {
        const txt = document.getElementById("handoffPreview").textContent;
        if (navigator.clipboard && navigator.clipboard.writeText) {
          navigator.clipboard.writeText(txt).then(() => showToast("Shift handoff report copied.")).catch(() => showToast("Copy ready."));
        } else {
          const ta = document.createElement("textarea");
          ta.value = txt; document.body.appendChild(ta); ta.select(); document.execCommand("copy"); document.body.removeChild(ta);
          showToast("Shift handoff report copied.");
        }
      });

      recomputeAndRender();
      if (window.lucide) window.lucide.createIcons();
    })();
  </script>
</body>
</html>
