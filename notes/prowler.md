# How Prowler links requirement to checks to findings, compared with CCCF's control to KPI to operational metrics.
- Prowler uses overlap control activities and control assessment methods to satisfy multiple controls. This simplifies reporting on the security posture and metrics gathering while still satisfying differing compliance requirements
- Prowler provides the raw metrics - the KPI and security posture target is a layer that I have to build on top. 
# Gaps: what Prowler doesn't give me that CCCF needs. 
- Does Prowler allow you to group by attack surface? What about organizing different environments (AWS, Azure, Google) under different attack surfaces - since this is the roll up model that the current security posture uses?
- Prowler allows control grouping but it doesn't seem like you can differentiate owner and operator by merely using the basic tagging function.
- Does prowler allow for more nuance than just "pass" or "fail for controls? Like "95% in compliance?" Many of our KPIs work with metrics such as this.
# Questions for Nick:
- How does the security posture differentiate between "not applicable" and "not measured" controls? Does automation pose a risk of smoothing these two categories into one?
- How do different environments (AWS, Azure, Google) roll up to attack surfaces? Do you need different tools to report control effectiveness for each? How do you integrate this data?
- What are the current tools for metric gathering? What're the tools for validation? Are they the same/different/depends?
