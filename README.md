<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#102d50">
<meta name="description" content="Inland Apex Leadership Co. — School Event Agreement and Reservation Deposit">
<title>Inland Apex Leadership Co. | School Onboarding</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">

<script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js"></script>

<style>
:root {
  --navy:#102d50;
  --blue:#1769aa;
  --orange:#f58220;
  --light:#f4f7fb;
  --ink:#172638;
  --muted:#64748b;
  --line:#dce4ed;
}

* { box-sizing:border-box; }

body {
  margin:0;
  font-family:Inter,Arial,sans-serif;
  background:var(--light);
  color:var(--ink);
  line-height:1.55;
}

/* HEADER */
header {
  background:var(--navy);
  color:white;
  padding:22px 20px;
  border-bottom:5px solid var(--orange);
}

.header-inner {
  max-width:1050px;
  margin:auto;
  display:flex;
  align-items:center;
  justify-content:flex-start;
}

.brand {
  color:#fff;
  font-size:clamp(17px, 3.4vw, 27px);
  font-weight:900;
  letter-spacing:.3px;
  line-height:1.2;
  white-space:nowrap;
}

.brand span {
  color:var(--orange);
}

/* PAGE LAYOUT */
main {
  width:min(920px, calc(100% - 28px));
  margin:36px auto 70px;
}

.panel {
  background:white;
  border:1px solid var(--line);
  border-radius:18px;
  padding:clamp(20px,4vw,38px);
  box-shadow:0 12px 35px rgba(16,45,80,.07);
}

.hidden { display:none!important; }

h1 {
  color:var(--navy);
  font-size:clamp(27px,4vw,38px);
  line-height:1.15;
  margin:0 0 12px;
}

h2 {
  color:var(--navy);
  margin-top:0;
}

#home h1 {
  color:var(--orange);
}

p { color:#475569; }

.eyebrow {
  color:var(--orange);
  font-size:12px;
  font-weight:900;
  letter-spacing:1.5px;
  text-transform:uppercase;
  margin-bottom:10px;
}

.intro {
  font-size:16px;
  max-width:680px;
}

.steps {
  display:flex;
  gap:8px;
  flex-wrap:wrap;
  margin:24px 0;
}

.step {
  border-radius:30px;
  padding:8px 13px;
  background:#edf2f7;
  color:#53657a;
  font-size:12px;
  font-weight:800;
}

.step.active {
  background:#fff0e3;
  color:#a94d00;
}

/* FORM */
label {
  display:block;
  color:var(--navy);
  font-weight:750;
  font-size:13px;
  margin:17px 0 7px;
}

input, textarea {
  width:100%;
  border:1px solid #cbd5e1;
  border-radius:9px;
  padding:13px 14px;
  font:inherit;
  font-size:15px;
  color:var(--ink);
  background:white;
}

input:focus, textarea:focus {
  outline:3px solid rgba(23,105,170,.13);
  border-color:var(--blue);
}

.grid {
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:0 18px;
}

/* BUTTONS */
button, .button {
  border:0;
  border-radius:9px;
  padding:14px 19px;
  font:inherit;
  font-weight:850;
  cursor:pointer;
  text-decoration:none;
  display:inline-flex;
  align-items:center;
  justify-content:center;
  gap:8px;
  transition:.15s ease;
}

button:hover, .button:hover {
  transform:translateY(-1px);
  filter:brightness(1.04);
}

button:disabled {
  opacity:.6;
  cursor:not-allowed;
  transform:none;
}

.primary {
  background:var(--orange);
  color:#fff;
}

.secondary {
  background:var(--navy);
  color:#fff;
}

.outline {
  background:white;
  color:var(--navy);
  border:1px solid #cbd5e1;
}

.button-row {
  display:flex;
  gap:12px;
  flex-wrap:wrap;
  margin-top:25px;
}

.button-row button { flex:1; }

.small-note {
  font-size:12px;
  color:var(--muted);
}

/* SIGNATURE PAD */
.signature-wrap {
  border:2px solid #cbd5e1;
  border-radius:12px;
  overflow:hidden;
  background:#fff;
  width:100%;
}

#signatureCanvas {
  display:block;
  width:100%;
  height:180px;
  background:#fff;
  touch-action:none;
  cursor:crosshair;
  user-select:none;
  -webkit-user-select:none;
}

.signature-tools {
  border-top:1px solid var(--line);
  padding:9px 12px;
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:10px;
  background:#f8fafc;
}

.signature-tools button {
  padding:7px 12px;
  font-size:12px;
}

/* MESSAGES */
.error {
  color:#b42318;
  font-size:13px;
  font-weight:700;
  margin-top:10px;
}

.success {
  color:#167044;
  font-size:14px;
  font-weight:700;
}

/* PAYMENT */
.payment-option {
  border:1px solid var(--line);
  border-radius:12px;
  padding:18px;
  margin:13px 0;
}

.payment-option h3 {
  margin:0 0 5px;
  color:var(--navy);
}

.payment-option p {
  margin:0 0 12px;
  font-size:14px;
}

.deposit-amount {
  font-size:38px;
  font-weight:900;
  color:var(--navy);
  margin:8px 0;
}

/* FOOTER */
footer {
  text-align:center;
  color:#718096;
  font-size:12px;
  padding:0 20px 35px;
}

/* AGREEMENT PREVIEW */
.agreement-preview {
  background:white;
  border:1px solid var(--line);
  border-radius:10px;
  padding:24px;
  margin-top:20px;
  max-height:650px;
  overflow:auto;
}

#agreementDocument {
  font-family:Arial,sans-serif;
  color:#111;
  font-size:10.5pt;
  line-height:1.38;
  background:white;
}

#agreementDocument h2 {
  color:#111;
  font-family:Arial,sans-serif;
  font-size:14pt;
  text-align:center;
  margin:0 0 20px;
}

#agreementDocument h3 {
  color:#111;
  font-family:Arial,sans-serif;
  font-size:11pt;
  margin:15px 0 4px;
  page-break-after:avoid;
}

#agreementDocument p {
  color:#111;
  margin:7px 0;
}

#agreementDocument .field {
  display:inline-block;
  border-bottom:1px solid #111;
  min-width:140px;
  padding:0 3px 2px;
  font-weight:600;
}

#agreementDocument .signature-image {
  max-width:230px;
  max-height:75px;
  object-fit:contain;
  display:block;
  margin:3px 0;
}

#agreementDocument table {
  width:100%;
  border-collapse:collapse;
  margin-top:8px;
  font-size:9.5pt;
}

#agreementDocument th,
#agreementDocument td {
  border:1px solid #555;
  padding:5px;
  text-align:left;
}

#agreementDocument .signature-section {
  margin-top:25px;
}

#agreementDocument .legal {
  white-space:normal;
}

@media(max-width:620px) {
  .grid { grid-template-columns:1fr; }

  header { padding:18px 12px; }

  .header-inner {
    justify-content:center;
  }

  .brand {
    font-size:clamp(15px, 4.1vw, 23px);
    letter-spacing:0;
  }

  .button-row { flex-direction:column; }

  .button-row button { width:100%; }

  .panel { padding:22px 18px; }

  .agreement-preview { padding:12px; }
}

@media print {
  body { background:white; }
  header, footer, main { display:none!important; }
}
</style>
</head>

<body>

<header>
  <div class="header-inner">
    <div class="brand">
      INLAND <span>APEX</span> LEADERSHIP CO.
    </div>
  </div>
</header>

<main>

  <!-- HOME -->
  <section id="home" class="panel">
    <h1>LET'S GET YOUR EVENT ON THE CALENDAR</h1>

    <p class="intro">
      The following pages are for completing your Event Agreement and serve as a way to submit your Reservation Deposit to secure your Apex Event.
    </p>

    <div class="steps">
      <span class="step active">1. Agreement</span>
      <span class="step">2. Reservation Deposit</span>
      <span class="step">3. You're all set</span>
    </div>

    <h2>The Event Agreement</h2>

    <p>
      You'll be able to review, sign, and download a PDF copy to submit to our team.
    </p>

    <button class="primary" onclick="showPage('formPage')">
      Complete Event Agreement →
    </button>
  </section>


  <!-- FORM -->
  <section id="formPage" class="panel hidden">
    <div class="eyebrow">Step 1 of 3</div>

    <h1>School &amp; Event Information</h1>

    <p>
      Enter your contact and event details below. Please double-check your email address so we can send you a copy of the completed agreement.
    </p>

    <form id="schoolForm" onsubmit="return false">

      <label for="customerName">School / Customer Name *</label>
      <input
        id="customerName"
        required
        placeholder="Example: Riverside Elementary"
      >

      <div class="grid">
        <div>
          <label for="eventStart">Event Start Date *</label>
          <input id="eventStart" type="date" required>
        </div>

        <div>
          <label for="eventEnd">Event End Date *</label>
          <input id="eventEnd" type="date" required>
        </div>
      </div>

      <label for="eventLocation">Event Location *</label>
      <input
        id="eventLocation"
        required
        placeholder="School address or event location"
      >

      <label for="customerTitle">Your Title / Position *</label>
      <input
        id="customerTitle"
        required
        placeholder="Example: Principal, PTO President"
      >

      <div class="grid">
        <div>
          <label for="customerPhone">Phone Number *</label>
          <input
            id="customerPhone"
            type="tel"
            required
            placeholder="(509) 555-1234"
          >
        </div>

        <div>
          <label for="customerEmail">Email Address *</label>
          <input
            id="customerEmail"
            type="email"
            required
            placeholder="you@school.org"
          >
        </div>
      </div>

      <label>Customer Signature *</label>

      <p class="small-note">
        Use your mouse, trackpad, finger, or stylus to sign in the box below.
      </p>

      <div class="signature-wrap">
        <canvas id="signatureCanvas"></canvas>

        <div class="signature-tools">
          <span class="small-note">Draw your signature above</span>

          <button
            type="button"
            class="outline"
            onclick="clearSignature()"
          >
            Clear / Redraw
          </button>
        </div>
      </div>

      <div id="formError" class="error" role="alert"></div>

      <div class="button-row">
        <button
          type="button"
          class="outline"
          onclick="showPage('home')"
        >
          ← Back
        </button>

        <button
          type="button"
          class="primary"
          onclick="prepareAgreement()"
        >
          Review Agreement →
        </button>
      </div>
    </form>
  </section>
