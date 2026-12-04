# Newton Paul Pitta

**Co-Founder & COO at Nasrev** · Programmatic advertising and ad exchange operations

I lead operations and partnerships at [Nasrev](https://nasrev.com), an independent ad exchange connecting publishers and advertisers. As CTO, I led partner integrations and managed auction performance. As COO, I bring that technical experience to publisher onboarding, commercial negotiations, and demand growth.

<a href="https://nasrev.com"><img src="https://nasrev.com/favicon.png" width="18" height="18" alt=""> <strong>Nasrev</strong></a> &nbsp;·&nbsp; <a href="https://www.linkedin.com/in/newtonpaulpitta/"><img src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.7.2/svgs/brands/linkedin.svg" width="18" height="18" alt=""> <strong>LinkedIn</strong></a>

## Areas of expertise

| Area | Focus |
| --- | --- |
| Exchange engineering | OpenRTB bid flow, auction latency, request throughput, and SSP/DSP integrations |
| Publisher monetization | OpenRTB and XML integrations, VAST video, connected TV (CTV), Google Ad Manager 360, and Google AdX |
| Performance and quality | Win rates, fill rates, earnings reporting, and invalid traffic prevention |
| Partner operations | Commercial terms, technical onboarding, account management, and demand expansion |

## Experience

### Co-Founder & COO · Nasrev
*June 2026 – Present*

- Lead programmatic operations and growth across OpenRTB, XML, VAST, and CTV monetization.
- Manage publisher, supply-side platform (SSP), and demand-side platform (DSP) relationships from commercial negotiations through onboarding and account management.
- Coordinate with technical teams on partner integrations and use performance data to identify opportunities to expand demand and improve publisher monetization.

### Co-Founder & CTO · Nasrev
*October 2025 – June 2026*

- Led OpenRTB, XML, and CTV integrations with SSP and DSP partners.
- Managed bid flow, auction performance, and system reliability as request volumes grew.
- Worked on win rates, fill rates, and traffic quality, including invalid traffic prevention.

## How an OpenRTB auction works

A simplified example of the request and response flow between the supply side, an exchange, and a buyer.

```mermaid
sequenceDiagram
    participant S as Publisher or SSP
    participant E as Ad exchange
    participant D as DSP
    S->>E: Send impression opportunity
    E->>D: Send OpenRTB bid request
    D-->>E: Return a bid or no-bid
    E->>E: Evaluate eligible bids within the deadline
    E-->>S: Return the winning response or no fill
```

Late bids can miss the auction. Even when buyers respond on time, an impression can go unfilled if every bid fails an eligibility check or falls below the price floor.

## Education

**Adikavi Nannaya University (AKNU)** · Bachelor’s degree in Computer Science  
*December 2021 – May 2024*
