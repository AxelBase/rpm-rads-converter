<script lang="ts">
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Privacy Policy | RPM to rad per second Converter</title>
  <meta name="description" content="Learn how the RPM to rad per second Converter protects your privacy with a fully client side, no data collection approach." />
  <meta property="og:title" content="Privacy Policy | RPM to rad per second Converter" />
  <meta property="og:description" content="Understand how your data is handled with a privacy first, browser based conversion tool." />
  <meta property="og:url" content="{base}/privacy" />
  <meta property="og:type" content="article" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
  <div class="breadcrumbs">
    <a href="{base}/">Home</a>
    <span>/</span>
    <p>Privacy Policy</p>
  </div>

  <article class="prose">
    <h1>Privacy Policy</h1>
    
    <p class="post-meta">Effective Date: April 29, 2026</p>

    <h2>1. Introduction</h2>
    <p>Welcome to the <strong>RPM to rad per second Converter</strong>. This tool is built with a strong commitment to <strong>privacy and simplicity</strong>. Our goal is to provide accurate conversion without collecting or processing any personal information.</p>
    <p>All functionality operates directly within your browser, meaning your data remains fully under your control at all times.</p>

    <h2>2. Information We Do Not Collect</h2>
    <p>We intentionally designed this tool to avoid collecting any form of data. We do not collect:</p>
    <ul>
      <li><strong>Personal information</strong> such as names, email addresses, or identifiers.</li>
      <li><strong>Usage data</strong> including IP address, device details, or browser information.</li>
      <li><strong>Input values</strong> entered into the converter fields.</li>
      <li><strong>Tracking data</strong> such as cookies, analytics, or behavioral metrics.</li>
    </ul>
    <p>Everything remains <strong>local to your device</strong> and is never transmitted externally.</p>

    <h2>3. How the Converter Works</h2>
    <p>The converter performs calculations entirely in your browser using built in functionality. When you enter a value, the conversion is computed instantly without sending any data over the internet.</p>
    <p>This approach ensures <strong>complete privacy and immediate responsiveness</strong>, making the tool reliable for both casual and professional use.</p>

    <h2>4. Third Party Resources</h2>
    <p>This website may load styling resources from public content delivery networks. These are used only for presentation and do not collect personal data through this tool. No advertising or analytics services are integrated.</p>

    <h2>5. Cookies and Storage</h2>
    <p>The converter does <strong>not use cookies</strong>, local storage, or session tracking. Your activity is not recorded, stored, or reused in any way.</p>

    <h2>6. Data Security</h2>
    <p>Since no data is collected or stored, there is <strong>no risk of data exposure</strong> from this tool. We recommend standard best practices such as using updated browsers for optimal security.</p>

    <h2>7. Children’s Privacy</h2>
    <p>This tool is intended for general use and does not knowingly collect information from children. Because no data is collected at all, there is no risk to younger users.</p>

    <h2>8. Global Compliance</h2>
    <p>By design, this tool aligns with privacy standards such as <strong>GDPR</strong> and <strong>CCPA</strong> because it does not collect or process personal data.</p>

    <h2>9. Policy Updates</h2>
    <p>We may update this policy to reflect changes in the tool or regulations. Any updates will be clearly posted with a revised effective date.</p>

    <h2>10. Contact</h2>
    <p>If you have questions about this policy, you may reach out through the project repository or official channels provided on the site.</p>

    <p class="italic-note"><em>Your privacy is respected by design. No tracking, no storage, no compromise.</em></p>
  </article>
</div>

<style>
  .post-layout { max-width: 800px; padding-top: 2rem; padding-bottom: 4rem; }
  .breadcrumbs { display: flex; align-items: center; gap: 0.5rem; margin-bottom: 1.5rem; font-size: 0.9rem; }
  .breadcrumbs a { color: var(--brand-green); }
  .breadcrumbs a:hover { text-decoration: underline; }
  .prose { line-height: 1.8; }
  .prose h1, .prose h2 { color: var(--brand-green); }
  .prose h1 { font-size: 2.5rem; }
  .prose h2 { margin-top: 2rem; }
  .prose ul { padding-left: 1.5rem; }
  .prose .italic-note { font-style: italic; text-align: center; margin-top: 3rem; }
</style>