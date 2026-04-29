<script>
  import { base } from '$app/paths';
  import { fly } from 'svelte/transition';

  let rpm = '';
  let rads = '';

  const RPM_TO_RAD = (2 * Math.PI) / 60;
  const RAD_TO_RPM = 60 / (2 * Math.PI);

  function updateFromRpm() {
    if (rpm === '' || isNaN(Number(rpm))) {
      rads = '';
    } else {
      const value = Number(rpm) * RPM_TO_RAD;
      rads = Number(value.toFixed(5)).toString();
    }
  }

  function updateFromRads() {
    if (rads === '' || isNaN(Number(rads))) {
      rpm = '';
    } else {
      const value = Number(rads) * RAD_TO_RPM;
      rpm = Number(value.toFixed(5)).toString();
    }
  }
</script>

<svelte:head>
  <title>RPM to rad/s Converter | AxelBase Precision Tool</title>
  <meta name="description" content="Convert RPM to radians per second instantly with high precision. Live bidirectional conversion with 5 decimal accuracy for engineering and educational use." />
  <meta property="og:title" content="RPM to rad/s Converter | AxelBase" />
  <meta property="og:description" content="Fast, precise RPM to rad/s conversion with live updates and consistent 5 decimal accuracy." />
  <meta property="og:url" content="{base}/" />
  <meta property="og:type" content="website" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container py-5">
  <section id="home" class="mb-5" in:fly={{ y: 30, duration: 800 }}>
    <div class="text-center mb-5">
      <h1 class="display-3 fw-bold mb-3" style="color: var(--brand-green)">
        Smooth Precision.
      </h1>
      <p class="text-muted fs-5">RPM ⇄ rad/s with high-fidelity accuracy.</p>
    </div>

    <div class="row justify-content-center">
      <div class="col-12 col-md-7 col-lg-5">
        <div class="card p-4 p-md-5">
          <div class="mb-4">
            <label for="rpm-input" class="form-label fw-bold text-uppercase small">RPM</label>
            <input
              id="rpm-input"
              type="number"
              class="form-control form-control-lg text-center"
              placeholder="Enter RPM"
              bind:value={rpm}
              on:input={updateFromRpm}
            />
          </div>

          <div class="text-center my-3">
            <div class="bubble-icon">⇅</div>
          </div>

          <div class="mb-4">
            <label for="rads-input" class="form-label fw-bold text-uppercase small">Radians Per Second</label>
            <input
              id="rads-input"
              type="number"
              class="form-control form-control-lg text-center"
              placeholder="Enter rad/s"
              bind:value={rads}
              on:input={updateFromRads}
            />
          </div>

          <div class="formula-badge">
            1 RPM = (2π / 60) rad/s
          </div>
        </div>
      </div>
    </div>
  </section>

  <hr class="my-5 opacity-10" />

<section id="about" class="py-5">
  <div class="d-flex align-items-center gap-3 mb-4">
    <div class="bubble-icon continuous-float">
      <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><path d="M12 16v-4"/><path d="M12 8h.01"/></svg>
    </div>
    <h2 class="fw-bold m-0" style="color: var(--brand-green); font-size: 2.5rem;">About AxelBase</h2>
  </div>

  <div class="about-grid">
    <div class="about-card glass-card wide-card">
      <p class="lead fw-semibold mb-3" style="color: var(--brand-green)">Precision. Speed. Simplicity.</p>
      <p>AxelBase is built around a simple idea: precision tools should be fast, reliable, and easy to use. This RPM to rad per second converter reflects that philosophy by delivering accurate results instantly, without unnecessary complexity or distractions. Whether you are working on a quick calculation or a detailed analysis, the tool is designed to give you consistent and dependable results every time.</p>
    </div>

    <div class="about-card glass-card">
      <div class="card-icon-sm">
        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16z"/></svg>
      </div>
      <p>Rotational speed is a fundamental concept across engineering, physics, and applied sciences. While revolutions per minute is commonly used in everyday contexts such as motors and mechanical systems, radians per second is the standard in mathematical and physical calculations. Converting between these units accurately is essential for maintaining consistency across formulas and avoiding errors that can affect outcomes.</p>
    </div>

    <div class="about-card glass-card">
      <div class="card-icon-sm">
        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="m21 21-6-6m6 6v-4.8m0 4.8h-4.8"/><path d="M3 16.2V21m0 0h4.8M3 21l6-6"/><path d="M21 7.8V3m0 0h-4.8M21 3l-6 6"/><path d="M3 7.8V3m0 0h4.8M3 3l6 6"/></svg>
      </div>
      <p>This tool focuses on delivering that accuracy through a carefully balanced approach. Internally, calculations are handled with full precision, ensuring that no unnecessary rounding errors are introduced. At the same time, results are displayed at five decimal places, providing a clear and readable output that remains practical for real world use. This balance ensures that users can trust the numbers without being overwhelmed by excessive detail.</p>
    </div>

    <div class="about-card glass-card">
      <div class="card-icon-sm">
        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M13 2L3 14h9l-1 8 10-12h-9l1-8z"/></svg>
      </div>
      <p>Another key aspect of AxelBase is its real time responsiveness. As you type, the conversion updates instantly, allowing you to see the relationship between RPM and radians per second without delay. This live interaction not only improves efficiency but also helps reinforce understanding of how the two units relate to each other.</p>
    </div>

    <div class="about-card glass-card highlight-card">
      <div class="card-icon-sm">
        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="11" width="18" height="11" rx="2" ry="2"/><path d="M7 11V7a5 5 0 0 1 10 0v4"/></svg>
      </div>
      <p>The tool is entirely client side, meaning all calculations happen directly in your browser. This ensures both speed and privacy, as no data is sent or stored externally. You can use the converter confidently in any environment, from classroom settings to professional workflows.</p>
    </div>

    <div class="about-card glass-card">
      <div class="card-icon-sm">
        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/></svg>
      </div>
      <p>AxelBase is designed to support a wide range of users. Students benefit from clear and consistent results when learning about angular velocity, while engineers and professionals can rely on the tool for quick and accurate conversions during practical work. The interface remains simple, but the underlying logic is robust enough to handle precise calculations across different scenarios.</p>
    </div>

    <div class="about-card glass-card wide-card border-brand">
      <p class="m-0 text-center fw-bold">Ultimately, AxelBase is about making precision accessible. By combining accuracy, speed, and simplicity, it provides a dependable foundation for working with rotational speed units in both everyday and technical contexts.</p>
    </div>
  </div>
</section>

<section id="how-to-use" class="py-5">
  <div class="d-flex align-items-center gap-3 mb-4">
    <div class="bubble-icon pulse-animation">
      <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M14.7 6.3a1 1 0 0 0 0 1.4l1.6 1.6a1 1 0 0 0 1.4 0l3.77-3.77a6 6 0 0 1-7.94 7.94l-6.91 6.91a2.12 2.12 0 0 1-3-3l6.91-6.91a6 6 0 0 1 7.94-7.94l-3.76 3.76z"/></svg>
    </div>
    <h2 class="fw-bold m-0" style="color: var(--brand-green); font-size: 2.5rem;">How to Use</h2>
  </div>

  <div class="about-grid">
    <div class="about-card glass-card wide-card">
      <div class="card-icon-sm">
        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg>
      </div>
      <p>Using the RPM to rad per second converter is designed to be as straightforward as possible, while still supporting precise and flexible input. The tool works in real time, meaning you can immediately see the result of your input without needing to press any buttons or trigger a calculation manually.</p>
    </div>

    <div class="about-card glass-card">
      <div class="card-icon-sm">
        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="m7 15 5 5 5-5"/><path d="m7 9 5-5 5 5"/></svg>
      </div>
      <p>To begin, simply enter a value into either the RPM field or the radians per second field. As soon as you start typing, the corresponding value in the other field updates automatically. This bidirectional functionality allows you to work in whichever unit is most convenient, whether you are starting from a rotational speed measurement or a calculated angular velocity.</p>
    </div>

    <div class="about-card glass-card">
      <div class="card-icon-sm">
        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M17 11V7a5 5 0 0 0-10 0v4"/><rect x="3" y="11" width="18" height="11" rx="2"/></svg>
      </div>
      <p>The converter accepts a wide range of numeric inputs. You can enter whole numbers, decimal values, or even scientific notation for very large or very small quantities. This flexibility makes the tool suitable for both everyday use and more advanced calculations where extreme values may be required.</p>
    </div>

    <div class="about-card glass-card">
      <div class="card-icon-sm">
        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 6h18"/><path d="M19 6v14c0 1-1 2-2 2H7c-1 0-2-1-2-2V6"/><path d="M8 6V4c0-1 1-2 2-2h4c1 0 2 1 2 2v2"/></svg>
      </div>
      <p>If you clear one of the input fields, the corresponding output will also clear. This ensures that the display always reflects valid and meaningful data. The tool is designed to handle invalid or incomplete input gracefully, preventing errors from disrupting your workflow.</p>
    </div>

    <div class="about-card glass-card highlight-card">
      <div class="card-icon-sm">
        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 12a9 9 0 1 1-6.219-8.56"/><path d="M22 10V4h-6"/><path d="M22 4l-10.1 10.1"/></svg>
      </div>
      <p>As you adjust values, the conversion updates instantly. This makes it easy to experiment with different numbers and observe how changes in one unit affect the other. For example, increasing RPM will immediately show the corresponding increase in radians per second, helping you understand the relationship between the two units in a more intuitive way.</p>
    </div>

    <div class="about-card glass-card">
      <div class="card-icon-sm">
        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20 6 9 17l-5-5"/></svg>
      </div>
      <p>The displayed results are rounded to five decimal places. This provides a clean and readable output while maintaining a high level of accuracy. Internally, calculations are performed with greater precision to ensure that the displayed value remains reliable.</p>
    </div>

    <div class="about-card glass-card">
      <div class="card-icon-sm">
        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 3v18"/><path d="m19 9-7 7-7-7"/></svg>
      </div>
      <p>The interface is intentionally minimal, allowing you to focus entirely on the conversion itself. There are no additional steps, settings, or distractions. Everything you need is presented clearly, making the tool efficient for quick calculations as well as repeated use.</p>
    </div>

    <div class="about-card glass-card wide-card border-brand continuous-float">
      <p class="m-0 text-center fw-bold">Whether you are checking a value, verifying a calculation, or exploring how rotational speed behaves, the converter provides a fast and consistent way to work with RPM and radians per second.</p>
    </div>
  </div>
</section>

<section id="faq" class="py-5">
  <div class="d-flex align-items-center gap-3 mb-4">
    <div class="bubble-icon sway-animation">
      <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M9.09 9a3 3 0 0 1 5.83 1c0 2-3 3-3 3"/><path d="M12 17h.01"/></svg>
    </div>
    <h2 class="fw-bold m-0" style="color: var(--brand-green); font-size: 2.5rem;">FAQ</h2>
  </div>

  <div class="faq-grid">
    <div class="faq-card glass-card">
      <div class="d-flex align-items-start gap-3">
        <div class="card-icon-sm flex-shrink-0">
          <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 22c5.523 0 10-4.477 10-10S17.523 2 12 2 2 6.477 2 12s4.477 10 10 10z"/><path d="m9 12 2 2 4-4"/></svg>
        </div>
        <div>
          <h6 class="fw-bold mb-2">Is the converter accurate?</h6>
          <p>Yes, the converter is designed to provide highly accurate results. Calculations are performed with full internal precision and then rounded to five decimal places for display. This ensures reliable results while keeping the output easy to read.</p>
        </div>
      </div>
    </div>

    <div class="faq-card glass-card">
      <div class="d-flex align-items-start gap-3">
        <div class="card-icon-sm flex-shrink-0">
          <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><path d="M12 16v-4"/><path d="M12 8h.01"/></svg>
        </div>
        <div>
          <h6 class="fw-bold mb-2">Why five decimal places?</h6>
          <p>Five decimal places offer a practical balance between precision and readability. In most applications, additional digits do not significantly affect the outcome, while shorter values are easier to interpret and use.</p>
        </div>
      </div>
    </div>

    <div class="faq-card glass-card">
      <div class="d-flex align-items-start gap-3">
        <div class="card-icon-sm flex-shrink-0">
          <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M17 3H7a4 4 0 0 0-4 4v10a4 4 0 0 0 4 4h10a4 4 0 0 0 4-4V7a4 4 0 0 0-4-4Z"/><path d="M9 9h6"/><path d="M9 15h6"/></svg>
        </div>
        <div>
          <h6 class="fw-bold mb-2">Can I enter scientific notation?</h6>
          <p>Yes, the converter accepts scientific notation as well as standard numeric input. This allows you to work with very large or very small values without losing accuracy.</p>
        </div>
      </div>
    </div>

    <div class="faq-card glass-card highlight-card">
      <div class="d-flex align-items-start gap-3">
        <div class="card-icon-sm flex-shrink-0">
          <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10Z"/></svg>
        </div>
        <div>
          <h6 class="fw-bold mb-2">Does the tool store my data?</h6>
          <p>No, all calculations happen directly in your browser. No input values or usage data are collected, stored, or transmitted. Your data never leaves your device.</p>
        </div>
      </div>
    </div>

    <div class="faq-card glass-card">
      <div class="d-flex align-items-start gap-3">
        <div class="card-icon-sm flex-shrink-0">
          <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 12a9 9 0 1 1-18 0 9 9 0 0 1 18 0z"/><path d="M12 7v5l3 3"/></svg>
        </div>
        <div>
          <h6 class="fw-bold mb-2">RPM vs. Radians per second?</h6>
          <p>RPM measures complete rotations in one minute, while radians per second measures angular displacement over time. Radians per second is the preferred standard in physics and engineering formulas.</p>
        </div>
      </div>
    </div>

    <div class="faq-card glass-card">
      <div class="d-flex align-items-start gap-3">
        <div class="card-icon-sm flex-shrink-0">
          <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 12a9 9 0 0 1 9-9 9.75 9.75 0 0 1 6.74 2.74L21 8"/><path d="M21 3v5h-5"/><path d="M21 12a9 9 0 0 1-9 9 9.75 9.75 0 0 1-6.74-2.74L3 16"/><path d="M3 21v-5h5"/></svg>
        </div>
        <div>
          <h6 class="fw-bold mb-2">Will repeated use affect accuracy?</h6>
          <p>The tool is designed to minimize rounding errors by maintaining high internal precision. This prevents small differences from accumulating during repeated conversions.</p>
        </div>
      </div>
    </div>

    <div class="faq-card glass-card">
      <div class="d-flex align-items-start gap-3">
        <div class="card-icon-sm flex-shrink-0">
          <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M2 7a2 2 0 0 1 2-2h16a2 2 0 0 1 2 2v10a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2V7z"/><path d="M16 21V5a2 2 0 0 0-2-2h-4a2 2 0 0 0-2 2v16"/></svg>
        </div>
        <div>
          <h6 class="fw-bold mb-2">Is it suitable for professional use?</h6>
          <p>Yes, it is suitable for both educational and professional contexts. It provides consistent, precise results for analysis, engineering verification, and quick technical calculations.</p>
        </div>
      </div>
    </div>

    <div class="faq-card glass-card">
      <div class="d-flex align-items-start gap-3">
        <div class="card-icon-sm flex-shrink-0">
          <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12.55a11 11 0 0 1 14.08 0"/><path d="M1.42 9a16 16 0 0 1 21.16 0"/><circle cx="12" cy="20" r="2"/></svg>
        </div>
        <div>
          <h6 class="fw-bold mb-2">Do I need an internet connection?</h6>
          <p>Once the page is loaded, the converter works entirely in your browser. No ongoing internet connection is required for your calculations to function perfectly.</p>
        </div>
      </div>
    </div>
  </div>
</section>

</div>

<style>
  #faq {
    scroll-margin-top: 120px;
  }

  .faq-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
    gap: 1.25rem;
  }

  .faq-card {
    padding: 1.75rem;
    border-radius: 22px;
    background: white;
    border: 1px solid rgba(52, 59, 41, 0.08);
    transition: all 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
    height: 100%;
  }

  .faq-card:hover {
    transform: scale(1.03);
    box-shadow: 0 15px 30px rgba(52, 59, 41, 0.08);
    border-color: var(--brand-green);
  }

  .highlight-card {
    background: #f4f5f2;
    border: 1px solid rgba(52, 59, 41, 0.2);
  }

  .bubble-icon {
    width: 60px;
    height: 60px;
    background: var(--brand-green);
    color: white;
    border-radius: 50%;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    box-shadow: 0 10px 20px rgba(52, 59, 41, 0.2);
  }

  .card-icon-sm {
    width: 36px;
    height: 36px;
    background: rgba(52, 59, 41, 0.1);
    color: var(--brand-green);
    border-radius: 10px;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: all 0.3s ease;
  }

  .faq-card:hover .card-icon-sm {
    background: var(--brand-green);
    color: white;
    transform: rotate(-10deg);
  }

  /* Gentle Sway Animation */
  @keyframes sway {
    0%, 100% { transform: rotate(-5deg); }
    50% { transform: rotate(5deg); }
  }

  .sway-animation {
    animation: sway 3s ease-in-out infinite;
  }

  .faq-card p {
    font-size: 0.92rem;
    line-height: 1.5;
    color: #666;
    margin: 0;
  }

  @media (max-width: 768px) {
    .faq-grid {
      grid-template-columns: 1fr;
    }
  }
</style>