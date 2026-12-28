---
layout: about
title: about
permalink: /
subtitle: Bristol, United Kingdom &middot; Sustainability Governance &amp; Human Development

selected_papers: false
social: true

announcements:
  enabled: true
  scrollable: false
  limit: 4

latest_posts:
  enabled: true
  scrollable: false
  limit: 3
---

<style>
  .ah-hero {
    display: grid;
    grid-template-columns: 1.05fr 0.95fr;
    gap: 28px;
    align-items: center;
    margin: 8px 0 32px;
    padding-bottom: 28px;
    border-bottom: 1px solid var(--global-divider-color);
  }
  .ah-kicker {
    display: inline-block;
    font-size: 0.78rem;
    font-weight: 700;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    color: var(--global-hover-color);
    margin-bottom: 10px;
  }
  .ah-hero-lead {
    font-family: "Roboto Slab", Georgia, serif;
    font-size: 1.32rem;
    line-height: 1.48;
    font-weight: 400;
    color: var(--global-text-color);
    margin: 0 0 18px;
  }
  .ah-cta-row {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    align-items: center;
  }
  .ah-btn-primary {
    display: inline-flex;
    align-items: center;
    min-height: 44px;
    padding: 0 18px;
    border-radius: 6px;
    background: var(--global-theme-color);
    color: #faf8f4 !important;
    font-size: 0.92rem;
    font-weight: 600;
    text-decoration: none !important;
    transition: background-color 0.15s ease;
  }
  .ah-btn-primary:hover {
    background: var(--global-hover-color);
    color: #ffffff !important;
  }
  .ah-btn-outline {
    display: inline-flex;
    align-items: center;
    min-height: 44px;
    padding: 0 16px;
    border-radius: 6px;
    border: 1px solid var(--global-divider-color);
    background: var(--global-card-bg-color);
    color: var(--global-text-color) !important;
    font-size: 0.92rem;
    font-weight: 600;
    text-decoration: none !important;
    transition: border-color 0.15s ease, color 0.15s ease;
  }
  .ah-btn-outline:hover {
    border-color: var(--global-theme-color);
    color: var(--global-theme-color) !important;
  }
  .ah-hero-media figure {
    margin: 0;
  }
  .ah-hero-media img {
    width: 100%;
    aspect-ratio: 16 / 10;
    object-fit: cover;
    border-radius: 10px;
    border: 1px solid var(--global-divider-color);
    display: block;
  }
  .ah-hero-caption {
    margin-top: 8px;
    font-size: 0.78rem;
    color: var(--global-text-color-light);
    line-height: 1.4;
  }
  article.clearfix {
    font-size: 1.02rem;
    line-height: 1.76;
  }
  /* Institutional Logo Wall */
  .ah-logo-band {
    margin: 30px 0 34px;
    padding: 26px 0 24px;
    border-top: 1px solid var(--global-divider-color);
    border-bottom: 1px solid var(--global-divider-color);
    text-align: center;
  }
  .ah-logo-heading {
    font-family: "Roboto Slab", Georgia, serif;
    font-size: 1.08rem;
    font-weight: 600;
    color: var(--global-text-color);
    margin: 0 0 6px;
  }
  .ah-logo-sub {
    font-size: 0.84rem;
    color: var(--global-text-color-light);
    margin: 0 0 20px;
  }
  .ah-logo-grid {
    display: grid;
    grid-template-columns: repeat(4, minmax(0, 1fr));
    gap: 12px;
  }
  .ah-logo-tile {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: space-between;
    gap: 8px;
    padding: 16px 12px 12px;
    background: #ffffff;
    border: 1px solid var(--global-divider-color);
    border-radius: 10px;
    min-height: 112px;
    transition: border-color 0.15s ease, transform 0.15s ease, box-shadow 0.15s ease;
  }
  .ah-logo-tile:hover {
    border-color: var(--global-theme-color);
    transform: translateY(-2px);
    box-shadow: 0 6px 18px rgba(14, 58, 54, 0.08);
  }
  .ah-logo-img-wrap {
    display: flex;
    align-items: center;
    justify-content: center;
    height: 52px;
    width: 100%;
  }
  .ah-logo-img-wrap img {
    max-height: 48px;
    max-width: 136px;
    width: auto;
    height: auto;
    object-fit: contain;
    display: block;
  }
  .ah-logo-title {
    font-size: 0.78rem;
    font-weight: 700;
    line-height: 1.2;
    color: #16211f;
    text-align: center;
  }
  .ah-logo-meta {
    font-size: 0.66rem;
    letter-spacing: 0.04em;
    text-transform: uppercase;
    color: #4b5e5a;
  }
  /* Signature Pillars */
  .ah-pillars {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 20px;
    margin: 28px 0 32px;
    padding: 22px 0;
    border-bottom: 1px solid var(--global-divider-color);
  }
  .ah-pillar h3 {
    font-family: "Roboto Slab", Georgia, serif;
    font-size: 1.02rem;
    font-weight: 600;
    margin: 0 0 8px;
    color: var(--global-text-color);
  }
  .ah-pillar p {
    font-size: 0.91rem;
    line-height: 1.6;
    color: var(--global-text-color-light);
    margin: 0 0 10px;
  }
  .ah-pillar a {
    font-size: 0.88rem;
    font-weight: 600;
    color: var(--global-theme-color);
    text-decoration: none;
  }
  .ah-pillar a:hover {
    color: var(--global-hover-color);
    text-decoration: underline;
  }
  /* Fellowship Highlights */
  .ah-fellow-band {
    margin: 0 0 32px;
    padding-bottom: 24px;
    border-bottom: 1px solid var(--global-divider-color);
  }
  .ah-fellow-head {
    display: flex;
    justify-content: space-between;
    align-items: baseline;
    flex-wrap: wrap;
    gap: 8px;
    margin-bottom: 14px;
  }
  .ah-fellow-head h2 {
    font-size: 1.25rem;
    margin: 0;
  }
  .ah-fellow-head a {
    font-size: 0.88rem;
    font-weight: 600;
    color: var(--global-theme-color);
    text-decoration: none;
  }
  .ah-fellow-head a:hover {
    color: var(--global-hover-color);
    text-decoration: underline;
  }
  .ah-fellow-grid {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 18px;
  }
  .ah-fellow-item {
    border-left: 3px solid var(--global-theme-color);
    padding-left: 14px;
  }
  .ah-fellow-year {
    font-size: 0.72rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.06em;
    color: var(--global-hover-color);
    margin-bottom: 4px;
  }
  .ah-fellow-item h3 {
    font-family: "Roboto Slab", Georgia, serif;
    font-size: 0.98rem;
    margin: 0 0 6px;
    color: var(--global-text-color);
  }
  .ah-fellow-item p {
    font-size: 0.88rem;
    line-height: 1.55;
    color: var(--global-text-color-light);
    margin: 0;
  }
  @media (max-width: 820px) {
    .ah-logo-grid {
      grid-template-columns: repeat(3, minmax(0, 1fr));
    }
    .ah-fellow-grid {
      grid-template-columns: 1fr;
    }
  }
  @media (max-width: 720px) {
    .ah-hero,
    .ah-pillars {
      grid-template-columns: 1fr;
    }
    .ah-logo-grid {
      grid-template-columns: repeat(2, minmax(0, 1fr));
    }
  }
</style>

<div class="ah-hero">
  <div>
    <span class="ah-kicker">Sustainability Governance &middot; Human Development</span>
    <p class="ah-hero-lead">
      Bridging grassroots public-health and community programmes in Bihar with corporate sustainability research and workplace safety in the UK.
    </p>
    <div class="ah-cta-row">
      <a class="ah-btn-primary" href="/projects/">Explore Selected Work</a>
      <a class="ah-btn-outline" href="/fellowships/">Fellowships</a>
      <a class="ah-btn-outline" href="/cv/">Read Full CV</a>
    </div>
  </div>
  <div class="ah-hero-media">
    <figure>
      <img src="/assets/img/hero-wills-memorial.jpg" alt="Golden-hour view inspired by Bristol's Wills Memorial Building rising above lush green parkland" loading="eager" fetchpriority="high" />
      <figcaption class="ah-hero-caption">Bristol, United Kingdom: connecting sustainability governance to public life.</figcaption>
    </figure>
  </div>
</div>

I grew up in Buxar, Bihar, and spent six years running community education and public-health programmes there before moving to Bristol for my master's. Most of my work sits in the gap between what organisations commit to on paper and what holds up in practice.

Managing five regional community centres and a team of more than twenty-five staff taught me why good intentions fail without reliable records. Paper logs slowed down quarterly reviews, so I rebuilt how we tracked attendance, leave, and programme spending, lifting reporting accuracy by 40% while keeping annual budgets within 2% of plan. During the 2021 COVID-19 wave, I worked with the local Department of Health on district vaccination outreach that reached over 10,000 residents. Alongside field delivery, I was selected as a United Nations Youth Representative on SDGs and completed fellowships with YLESA (U.S. Embassy India &amp; LEAD India), the Caux Scholars Program (Initiatives of Change USA), and the KAICIID International Dialogue Centre.

In the UK, I completed a master's in Management (CSR &amp; Sustainability) at the University of Bristol and an Executive Certificate in AI and Digital Transformation at Sa&iuml;d Business School, Oxford. Under Prof. Hinrich Voss at Bristol, I examined twelve years of CSR and diversity filings (2013&ndash;2024) across TCS, Infosys, Wipro, Cisco India, and Google India to trace where voluntary corporate pledges translated into verifiable governance. I also worked on live sustainability briefs for HSBC Bank in London, OVO Energy in Bristol, and Burges Salmon. Outside university, I chaired the National Overseas Students Network for 500+ postgraduates, worked across nine Bristol schools supporting student behaviour and safeguarding, and now serve in Bristol as an Environment, Health and Safety Supervisor with Mitie.

<section class="ah-logo-band" aria-label="Institutions studied, represented, and advised">
  <h2 class="ah-logo-heading">Educated, Represented &amp; Advised Across</h2>
  <p class="ah-logo-sub">Selected universities, global fellowships, UK corporate briefs, and operational institutions.</p>

  <div class="ah-logo-grid">
    <div class="ah-logo-tile">
      <div class="ah-logo-img-wrap"><img src="/assets/img/logos/bristol.svg" alt="University of Bristol coat of arms" loading="lazy" /></div>
      <div><div class="ah-logo-title">University of Bristol</div><div class="ah-logo-meta">MSc &middot; Merit</div></div>
    </div>
    <div class="ah-logo-tile">
      <div class="ah-logo-img-wrap"><img src="/assets/img/logos/oxford.svg" alt="University of Oxford coat of arms" loading="lazy" /></div>
      <div><div class="ah-logo-title">Oxford Sa&iuml;d</div><div class="ah-logo-meta">Executive AI</div></div>
    </div>
    <div class="ah-logo-tile">
      <div class="ah-logo-img-wrap"><img src="/assets/img/logos/un.svg" alt="United Nations emblem" loading="lazy" /></div>
      <div><div class="ah-logo-title">United Nations</div><div class="ah-logo-meta">SDGs Youth Rep</div></div>
    </div>
    <div class="ah-logo-tile">
      <div class="ah-logo-img-wrap"><img src="/assets/img/logos/us-state.svg" alt="U.S. Department of State seal" loading="lazy" /></div>
      <div><div class="ah-logo-title">U.S. Embassy &middot; YLESA</div><div class="ah-logo-meta">National Fellow</div></div>
    </div>

    <div class="ah-logo-tile">
      <div class="ah-logo-img-wrap"><img src="/assets/img/logos/iofc.png" alt="Initiatives of Change logo" loading="lazy" /></div>
      <div><div class="ah-logo-title">Caux Scholars</div><div class="ah-logo-meta">IofC USA</div></div>
    </div>
    <div class="ah-logo-tile">
      <div class="ah-logo-img-wrap"><img src="/assets/img/logos/kaiciid.svg" alt="KAICIID International Dialogue Centre logo" loading="lazy" /></div>
      <div><div class="ah-logo-title">KAICIID</div><div class="ah-logo-meta">Dialogue Fellow</div></div>
    </div>
    <div class="ah-logo-tile">
      <div class="ah-logo-img-wrap"><img src="/assets/img/logos/spjimr.png" alt="SPJIMR logo" loading="lazy" /></div>
      <div><div class="ah-logo-title">SPJIMR</div><div class="ah-logo-meta">PGPDM</div></div>
    </div>
    <div class="ah-logo-tile">
      <div class="ah-logo-img-wrap"><img src="/assets/img/logos/cnlu.png" alt="Chanakya National Law University logo" loading="lazy" /></div>
      <div><div class="ah-logo-title">CNLU Patna</div><div class="ah-logo-meta">CSR &amp; Law</div></div>
    </div>

    <div class="ah-logo-tile">
      <div class="ah-logo-img-wrap"><img src="/assets/img/logos/hsbc.svg" alt="HSBC logo" loading="lazy" /></div>
      <div><div class="ah-logo-title">HSBC Bank</div><div class="ah-logo-meta">ESG Brief</div></div>
    </div>
    <div class="ah-logo-tile">
      <div class="ah-logo-img-wrap"><img src="/assets/img/logos/ovo.svg" alt="OVO Energy logo" loading="lazy" /></div>
      <div><div class="ah-logo-title">OVO Energy</div><div class="ah-logo-meta">ESG Brief</div></div>
    </div>
    <div class="ah-logo-tile">
      <div class="ah-logo-img-wrap"><img src="/assets/img/logos/burges-salmon.svg" alt="Burges Salmon logo" loading="lazy" /></div>
      <div><div class="ah-logo-title">Burges Salmon</div><div class="ah-logo-meta">ESG Brief</div></div>
    </div>
    <div class="ah-logo-tile">
      <div class="ah-logo-img-wrap"><img src="/assets/img/logos/mitie.svg" alt="Mitie logo" loading="lazy" /></div>
      <div><div class="ah-logo-title">Mitie</div><div class="ah-logo-meta">EHS Supervisor</div></div>
    </div>
  </div>
</section>

<section class="ah-fellow-band" aria-label="Featured global fellowships">
  <div class="ah-fellow-head">
    <h2>Global Fellowships</h2>
    <a href="/fellowships/">Read full fellowship stories &rarr;</a>
  </div>
  <div class="ah-fellow-grid">
    <div class="ah-fellow-item">
      <div class="ah-fellow-year">2021&ndash;2022 &middot; U.S. Embassy India &amp; LEAD India</div>
      <h3>YLESA Fellow</h3>
      <p>Selected among 90 youth leaders across 100+ sessions on systems thinking, adaptive leadership, and community action projects showcased to U.S. Embassy officials.</p>
    </div>
    <div class="ah-fellow-item">
      <div class="ah-fellow-year">2022&ndash;2024 &middot; Initiatives of Change USA</div>
      <h3>Caux Scholar</h3>
      <p>Trained in conflict transformation, restorative justice, and trust-building across divided communities as part of an international peacebuilding cohort.</p>
    </div>
    <div class="ah-fellow-item">
      <div class="ah-fellow-year">2018&ndash;2021 &middot; KAICIID International Dialogue Centre</div>
      <h3>Dialogue for Peace Fellow</h3>
      <p>UN-affiliated interreligious and intercultural dialogue fellowship focused on pluralism, youth advocacy, and community cohesion in South Asia.</p>
    </div>
  </div>
</section>

<div class="ah-pillars">
  <div class="ah-pillar">
    <h3>Corporate Accountability</h3>
    <p>Twelve-year empirical audit of CSR, human rights, and diversity disclosures across five global technology firms under Prof. Hinrich Voss.</p>
    <a href="/projects/1_csr_deib_audit/">Read the research note &rarr;</a>
  </div>
  <div class="ah-pillar">
    <h3>UK ESG &amp; Transition Briefs</h3>
    <p>Live postgraduate evaluations for HSBC Bank, OVO Energy, and Burges Salmon using UK SRS (S1/S2), GHG Protocol, and PPN 006.</p>
    <a href="/projects/2_esg_consulting/">View the consulting briefs &rarr;</a>
  </div>
  <div class="ah-pillar">
    <h3>Human Development &amp; Safety</h3>
    <p>Six years running multi-site education and 10,000+ health outreach in Bihar alongside safeguarding, mediation, and EHS work in Bristol.</p>
    <a href="/projects/3_operations_audit/">See field operations &rarr;</a>
  </div>
</div>
