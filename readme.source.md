<!-- Burnt Orange & Ivory: background #1D1816; surface #2B211C; ivory #F8F0E8; muted #C2ACA0; orange #F29D68; accent #D8B58D; border #4F3B30; CTA #B74B24. -->

```aura width=860 height=300
<div style={{ position: 'relative', display: 'flex', flexDirection: 'column', justifyContent: 'space-between', width: '100%', height: '100%', overflow: 'hidden', borderRadius: 20, background: '#1D1816', border: '1px solid #4F3B30', fontFamily: 'Inter, sans-serif', padding: '34px 42px' }}>
  <style>{`
    @keyframes orbit { to { transform: rotate(360deg); } }
    @keyframes breathe { 0%, 100% { opacity: .5; } 50% { opacity: 1; } }
    #orbit { animation: orbit 24s linear infinite; transform-origin: 742px 151px; }
    #signal { animation: breathe 2.4s ease-in-out infinite; }
  `}</style>
  <svg width="860" height="300" style={{ position: 'absolute', top: 0, left: 0 }}>
    <defs>
      <pattern id="grid" width="42" height="42" patternUnits="userSpaceOnUse">
        <path d="M 42 0 L 0 0 0 42" fill="none" stroke="rgba(79,59,48,.42)" strokeWidth="1" />
      </pattern>
      <radialGradient id="orangeGlow" cx="88%" cy="48%" r="52%">
        <stop offset="0%" stopColor="rgba(242,157,104,.17)" />
        <stop offset="100%" stopColor="rgba(242,157,104,0)" />
      </radialGradient>
      <radialGradient id="ivoryGlow" cx="5%" cy="0%" r="72%">
        <stop offset="0%" stopColor="rgba(216,181,141,.13)" />
        <stop offset="100%" stopColor="rgba(216,181,141,0)" />
      </radialGradient>
    </defs>
    <rect width="860" height="300" fill="url(#grid)" />
    <rect width="860" height="300" fill="url(#orangeGlow)" />
    <rect width="860" height="300" fill="url(#ivoryGlow)" />
    <g id="orbit">
      <circle cx="742" cy="151" r="82" fill="none" stroke="rgba(242,157,104,.34)" strokeWidth="1" strokeDasharray="4 10" />
      <circle cx="742" cy="69" r="4" fill="#F29D68" />
    </g>
    <circle cx="742" cy="151" r="53" fill="rgba(29,24,22,.64)" stroke="rgba(216,181,141,.34)" />
    <path d="M714 164 L731 147 L744 158 L772 130" fill="none" stroke="#F29D68" strokeWidth="3" strokeLinecap="round" strokeLinejoin="round" />
    <circle cx="772" cy="130" r="4" fill="#D8B58D" />
  </svg>

  <div style={{ position: 'relative', display: 'flex', alignItems: 'center', justifyContent: 'space-between' }}>
    <span style={{ color: '#D8B58D', fontSize: 12, fontWeight: 800, fontFamily: 'monospace', letterSpacing: 2.2 }}>MARVRCH / PROFILE</span>
    <div style={{ display: 'flex', alignItems: 'center', gap: 8, border: '1px solid rgba(242,157,104,.28)', borderRadius: 999, background: 'rgba(43,33,28,.58)', padding: '7px 12px' }}>
      <span id="signal" style={{ width: 7, height: 7, borderRadius: 999, background: '#F29D68' }} />
      <span style={{ color: '#F8F0E8', fontSize: 11, fontFamily: 'monospace', letterSpacing: 1 }}>JAKARTA, INDONESIA</span>
    </div>
  </div>

  <div style={{ position: 'relative', display: 'flex', flexDirection: 'column', width: 610 }}>
    <span style={{ color: '#F8F0E8', fontSize: 50, fontWeight: 800, lineHeight: 1.04, letterSpacing: -1.4 }}>Marvin Chandiary</span>
    <span style={{ color: '#F29D68', fontSize: 18, fontWeight: 700, marginTop: 12 }}>Data Engineering</span>
    <span style={{ color: '#C2ACA0', fontSize: 15, lineHeight: 1.55, marginTop: 12, maxWidth: 570 }}>Building reusable pipelines and dependable data foundations.</span>
  </div>

  <div style={{ position: 'relative', display: 'flex', alignItems: 'center', gap: 9 }}>
    {['DATA PIPELINES', 'DATA QUALITY', 'LEARNING BY BUILDING'].map(function(item, index) {
      return <span key={item} style={{ color: index === 2 ? '#D8B58D' : '#F8F0E8', border: '1px solid rgba(194,172,160,.22)', borderRadius: 7, background: 'rgba(43,33,28,.72)', padding: '7px 10px', fontSize: 10, fontWeight: 700, fontFamily: 'monospace', letterSpacing: .7 }}>{item}</span>;
    })}
  </div>
</div>
```

<p align="center">
  <a href="https://www.datascienceportfol.io/marvinchandiary"><img src="https://img.shields.io/badge/Portfolio-B74B24?style=for-the-badge&logo=googlechrome&logoColor=FBF6EF" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/marvinchandiary"><img src="https://img.shields.io/badge/LinkedIn-B74B24?style=for-the-badge&logo=linkedin&logoColor=FBF6EF" alt="LinkedIn" /></a>
  <a href="mailto:marvinchandiary@gmail.com"><img src="https://img.shields.io/badge/Email-B74B24?style=for-the-badge&logo=gmail&logoColor=FBF6EF" alt="Email" /></a>
  <a href="https://drive.google.com/file/d/1lQHH1OpiArFIfbbTV92y0YXVZJhw-1rv/view?usp=sharing"><img src="https://img.shields.io/badge/Resume-B74B24?style=for-the-badge&logo=readme&logoColor=FBF6EF" alt="Resume" /></a>
</p>

<p align="center"><sub>Information Systems student at BINUS University · Focused on data engineering</sub></p>

## About

With a background in analytics, I’m focused on data engineering and building reusable systems that make data reliable and useful. I approach this work with an understanding of how people use data, alongside a growing interest in the engineering that supports it.

Through hands-on projects, I’m strengthening my ability to design, test, and operate data pipelines, with an emphasis on data quality and maintainable workflows.

<table>
  <tr>
    <td width="33%" valign="top">
      <strong>01 · Ingest</strong><br><br>
      <sub>Collect data from multiple sources while preserving raw inputs and source context.</sub>
    </td>
    <td width="33%" valign="top">
      <strong>02 · Transform</strong><br><br>
      <sub>Shape raw data into tested, consistent models that are ready to use.</sub>
    </td>
    <td width="33%" valign="top">
      <strong>03 · Orchestrate</strong><br><br>
      <sub>Coordinate pipeline tasks, handle failures, and keep data refreshes repeatable.</sub>
    </td>
  </tr>
</table>

## Toolbox

### Languages & processing

<p>
  <img src="https://img.shields.io/badge/Python-FBF6EF?style=for-the-badge&logo=python&logoColor=B74B24" alt="Python" height="40" />
  <img src="https://img.shields.io/badge/SQL-FBF6EF?style=for-the-badge&logoColor=B74B24" alt="SQL" height="40" />
  <img src="https://img.shields.io/badge/PySpark-FBF6EF?style=for-the-badge&logo=apachespark&logoColor=B74B24" alt="PySpark" height="40" />
</p>

### Platforms & storage

<p>
  <img src="https://img.shields.io/badge/Databricks-FBF6EF?style=for-the-badge&logo=databricks&logoColor=B74B24" alt="Databricks" height="40" />
  <img src="https://img.shields.io/badge/Delta_Lake-FBF6EF?style=for-the-badge&logoColor=B74B24" alt="Delta Lake" height="40" />
  <img src="https://img.shields.io/badge/BigQuery-FBF6EF?style=for-the-badge&logo=googlebigquery&logoColor=B74B24" alt="BigQuery" height="40" />
  <img src="https://img.shields.io/badge/Snowflake-FBF6EF?style=for-the-badge&logo=snowflake&logoColor=B74B24" alt="Snowflake" height="40" />
  <img src="https://img.shields.io/badge/DuckDB-FBF6EF?style=for-the-badge&logo=duckdb&logoColor=B74B24" alt="DuckDB" height="40" />
  <img src="https://img.shields.io/badge/Parquet-FBF6EF?style=for-the-badge&logo=apacheparquet&logoColor=B74B24" alt="Parquet" height="40" />
</p>

### Transformation & orchestration

<p>
  <img src="https://img.shields.io/badge/dbt-FBF6EF?style=for-the-badge&logo=dbt&logoColor=B74B24" alt="dbt" height="40" />
  <img src="https://img.shields.io/badge/Apache_Airflow-FBF6EF?style=for-the-badge&logo=apacheairflow&logoColor=B74B24" alt="Apache Airflow" height="40" />
  <img src="https://img.shields.io/badge/Docker-FBF6EF?style=for-the-badge&logo=docker&logoColor=B74B24" alt="Docker" height="40" />
  <img src="https://img.shields.io/badge/Git-FBF6EF?style=for-the-badge&logo=git&logoColor=B74B24" alt="Git" height="40" />
</p>

### Serving & visualization

<p>
  <img src="https://img.shields.io/badge/Streamlit-FBF6EF?style=for-the-badge&logo=streamlit&logoColor=B74B24" alt="Streamlit" height="40" />
  <img src="https://img.shields.io/badge/Looker_Studio-FBF6EF?style=for-the-badge&logo=looker&logoColor=B74B24" alt="Looker Studio" height="40" />
  <img src="https://img.shields.io/badge/Power_BI-FBF6EF?style=for-the-badge&logoColor=B74B24" alt="Power BI" height="40" />
  <img src="https://img.shields.io/badge/Tableau-FBF6EF?style=for-the-badge&logoColor=B74B24" alt="Tableau" height="40" />
</p>

## Selected work

| Project | What it demonstrates | Stack |
| :--- | :--- | :--- |
| **[AirLens Air Quality Platform](https://github.com/marvrch/airlens_air_quality_platform)** | Scheduled air-quality pipeline across 20 cities, with multi-API ingestion, tested data models, and containerized orchestration. | `Databricks` `dbt` `Airflow` `DuckDB` |
| **[ShopStream Lakehouse](https://github.com/marvrch/shopstream_lakehouse)** | Retail lakehouse with Bronze–Silver–Gold batch processing and a separate pipeline for simulated order events. | `Databricks` `PySpark` `Delta Lake` `Lakeflow` |
| **[Kimia Farma Performance Analytics](https://github.com/marvrch/Kimia-Farma-Performance-Analytics)** | Sales, profit, and branch performance analysis for 2020–2023, presented through an interactive dashboard. | `BigQuery` `Looker Studio` |

> **Current focus:** pipeline design, data quality, and orchestration through hands-on projects.

## GitHub pulse

<p align="center">
  <img src="https://github-readme-activity-graph.ashutosh-dwivedi0710.workers.dev/graph?username=marvrch&bg_color=1D1816&color=C2ACA0&title_color=F29D68&line=F29D68&point=D8B58D&area_color=F29D68&area=true&hide_border=true" alt="Marvin's GitHub contribution graph" />
</p>

<details>
  <summary><strong>More GitHub statistics</strong></summary>
  <br>
  <p align="center">
    <a href="https://github.com/stats-organization/github-stats-extended"><img height="180" src="https://github-stats-extended.vercel.app/api?username=marvrch&show_icons=true&count_private=true&title_color=F29D68&text_color=F8F0E8&icon_color=F29D68&bg_color=1D1816&border_color=4F3B30&border_radius=8" alt="Marvin's GitHub statistics" /></a>
    <img height="180" src="https://github-stats-extended.vercel.app/api/top-langs?username=marvrch&layout=compact&langs_count=8&title_color=F29D68&text_color=F8F0E8&icon_color=F29D68&bg_color=1D1816&border_color=4F3B30&border_radius=8" alt="Most used languages" />
  </p>
  <p align="center"><sub>Language statistics reflect public repository code, not proficiency.</sub></p>
</details>

---

<p align="center">
  <sub>Build clearly · Measure honestly · Keep learning</sub><br>
  <sub>Header rendered with <a href="https://github.com/collectioneur/readme-aura">readme-aura</a>.</sub>
</p>

