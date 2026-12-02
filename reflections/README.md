
# Course Reflections

**Author:** Hisham D. Macaraya  
**Course:** ITAI 3375 – Curating Data for AI Optimization  
**Institution:** Houston City College  
**Semester:** Fall 2026

---

## 1. Overall Learning Experience

At the beginning of this course, I primarily associated data curation with collecting, cleaning, organizing, and preparing data for analysis or artificial intelligence. Throughout the semester, I developed a broader understanding of what data curation actually involves.

I learned that data curation is fundamentally about professional judgment. It requires making informed decisions about what data should be collected, retained, corrected, excluded, documented, and made available for reuse.

Having a large dataset does not necessarily mean having a valuable dataset. Its value depends on its quality, reliability, relevance, provenance, and suitability for its intended purpose.

This course helped me understand that the success of an artificial intelligence system depends not only on the model or algorithm but also on the quality of the information provided to it.

---

## 2. Data as a Strategic Asset

One of the concepts that stood out to me was understanding data as a strategic organizational asset.

In my first assignment, I examined nursing quality improvement and clinical outcomes analytics, particularly Press Ganey's National Database of Nursing Quality Indicators (NDNQI).

This assignment helped me recognize that the competitive value of a healthcare database comes not only from the amount of information it contains but also from its standardized definitions, historical records, institutional relationships, and established collection processes.

A competitor may be able to recreate similar software, but reproducing decades of reliable and standardized clinical information is a much greater challenge.

If I were to revisit this assignment, I would incorporate an actual public or synthetic healthcare dataset to demonstrate how inconsistent clinical definitions and missing information can affect quality measurements.

---

## 3. FAIR Principles, Licensing, and Documentation

The coursework on FAIR principles, dataset licensing, repository evaluation, and dataset documentation introduced me to responsibilities that extend beyond technical data preparation.

I learned that making data accessible does not necessarily mean making it publicly available. Some information requires restrictions because of privacy, security, consent, or licensing considerations.

Another important distinction is that publicly available data are not automatically appropriate for every purpose.

A dataset may have a permissive license while still presenting ethical or privacy concerns.

Moving forward, I would incorporate licensing and provenance checks earlier in the data acquisition process rather than waiting until the data have already been collected and processed.

I would also establish a consistent documentation template covering:

- Dataset source and ownership
- Licensing and usage permissions
- Collection methods
- Data transformations
- Known limitations
- Intended and inappropriate uses
- Maintenance and retention requirements

This would improve transparency and reduce the risk of using data without fully understanding its origins or restrictions.

---

## 4. Data Quality and Professional Judgment

One of the most significant lessons from this course was that data quality is contextual.

A dataset that is appropriate for an educational exercise may not be suitable for a production system, a regulatory application, or clinical decision-making.

Missing values, duplicate records, and inconsistent categories should not automatically be treated as errors without understanding their context.

For example, in healthcare, a missing laboratory result may indicate that a test was not performed rather than that information was accidentally omitted.

Removing or replacing these values without understanding their meaning could introduce additional problems.

The coursework reinforced the importance of documenting the rationale behind decisions instead of relying entirely on automated cleaning procedures.

In future projects, I would establish explicit quality and acceptance criteria before beginning data processing. I would also maintain a decision log explaining why certain records were retained, corrected, flagged, quarantined, or rejected.

---

## 5. Midterm Project Reflection

### Diabetes 130-US Hospitals: Audit and Curation Pilot

The midterm project was one of the most meaningful components of this course because it allowed me to apply data curation principles to a healthcare dataset.

Working with my teammate, Katherine Stanton, we examined 101,766 hospital encounters to evaluate data quality, demographic representation, governance, and suitability for educational analysis of hospital readmissions.

### Key Findings

| Metric | Result |
|---|---:|
| Original hospital encounters | 101,766 |
| Unique patients | 71,518 |
| Patients with multiple encounters | 16,773 |
| Manually reviewed encounters | 50 |
| Sampled encounters with quality problems | 7 |
| Sample quality problem rate | 14% |
| Encounters with unresolved category mappings | 1,468 |
| Final curated encounters | 69,990 |
| Total encounters removed | 31,776 |
| Percentage of encounters removed | 31.2% |

### What Surprised Me

One of the most important findings was that apparently reasonable data-cleaning and filtering decisions could change the demographic composition of a dataset.

Our filtering process removed approximately 31.2% of the original encounters. However, the removal rates were not consistent across demographic groups.

| Demographic Category | Encounters Removed |
|---|---:|
| African American | 34.3% |
| Caucasian | 31.3% |
| Hispanic | 26.3% |
| Asian | 23.9% |
| Other | 23.6% |
| Race Not Recorded | 15.6% |

*Demographic categories follow the terminology of the original dataset.*

This demonstrated that improving one aspect of data quality does not necessarily improve every other aspect.

A dataset may become more consistent while becoming less representative of certain populations.

### Challenges and Unresolved Issues

Several questions could not be fully resolved during the project.

- We could not establish whether lower encounter identifiers consistently represented earlier hospital encounters.
- The original patient consent process could not be independently verified.
- The exact de-identification procedures were not fully established.
- Some diagnosis codes appeared to have lost leading zeros.
- Some categorical mappings remained unresolved.
- Only the first three diagnosis fields were available for examination.
- The historical dataset may not reflect current healthcare practices.

These limitations were documented rather than concealed or resolved through unsupported assumptions.

### What I Would Do Differently

If I were to repeat this project, I would:

- Establish more detailed acceptance criteria before processing the dataset.
- Compare multiple filtering strategies.
- Investigate whether encounter identifiers reliably represent chronological order.
- Conduct additional targeted sampling of underrepresented demographic groups.
- Evaluate the effects of filtering on both representation and analytical usefulness.
- Maintain a more detailed transformation and decision log.
- Strengthen the privacy and governance review before broader distribution.

The project reinforced my understanding that responsible data curation involves balancing technical quality, analytical usefulness, fairness, and ethical considerations.

---

## 6. Extraction Pipelines, Knowledge Bases, and AI Datasets

The laboratory activities expanded my understanding of how data curation supports different artificial intelligence applications.

Information extraction pipelines, instruction and preference datasets, knowledge bases, annotation workflows, and synthetic datasets each present different quality challenges.

For example, a knowledge base requires more than collecting documents. The information must also be organized, appropriately described, maintained, and evaluated for retrieval quality.

Similarly, instruction and preference datasets require attention to consistency, representation, and the quality of human judgment used to produce them.

Synthetic data introduces another important consideration. Although generated data can help address limitations in data availability, it should not automatically be considered representative or reliable.

In future AI projects, I would place greater emphasis on evaluating the quality of the underlying information before evaluating the performance of the AI system itself.

---

## 7. Data Governance and Responsible AI

The governance and compliance components of this course helped me understand that data management involves responsibilities to organizations, individuals, and other stakeholders.

Data governance is not simply a collection of policies. It establishes accountability for how information is collected, accessed, maintained, protected, and reused.

This is particularly relevant to my interest in healthcare, where information may contain sensitive clinical and demographic details.

Even when a healthcare dataset is publicly available, important questions may remain about consent, privacy, representation, and appropriate secondary use.

I learned that a data curator does not need to independently resolve every legal or regulatory question. However, the curator must recognize potential risks, document uncertainties, and escalate concerns to the appropriate authority.

In future projects, I would treat governance as an ongoing responsibility throughout the data lifecycle rather than a final compliance exercise.

---

## 8. Vendor Evaluation and Business Considerations

Another important aspect of this course was understanding the business and economic considerations associated with data curation.

Organizations operate with limited budgets, personnel, computing resources, and time. Consequently, not every data-quality issue can receive the same level of attention.

Data curators must understand how to prioritize work according to organizational value, risk, and downstream consequences.

Vendor evaluation also requires looking beyond pricing and technical capabilities. Important considerations include:

- Data provenance
- Licensing and ownership
- Quality assurance procedures
- Security and privacy practices
- Annotation workforce qualifications
- Accountability and transparency
- Maintenance and support
- Long-term costs and vendor dependency

The cost modeling and budget reduction coursework reinforced the importance of considering trade-offs rather than assuming that more spending or more data will automatically produce better results.

I would apply these principles by evaluating the total cost, risks, and expected value of data acquisition and maintenance before recommending an investment.

---

## 9. Challenges and Areas for Improvement

Not every aspect of this semester went as planned.

I submitted the knowledge base and synthetic dataset laboratory activities later than their original deadlines.

This highlighted an area where I need to improve: managing the time required for technical experimentation, documentation, and competing academic responsibilities.

Completing a technical exercise is only one part of producing a useful professional artifact. Testing, documenting results, explaining limitations, and preparing the work for another person also require time.

In future projects, I would improve my workflow by:

- Breaking larger assignments into smaller milestones.
- Starting technical exercises earlier.
- Allocating dedicated time for testing and documentation.
- Maintaining version-controlled project files throughout development.
- Establishing clear completion and acceptance criteria.
- Recording unsuccessful approaches while they occur.
- Allowing additional time for unexpected technical issues.

These improvements would help me produce more consistent and reproducible work while reducing unnecessary deadline pressure.

---

## 10. Application to My Career

My academic interests in artificial intelligence and nursing provide an opportunity to apply the principles of this course to healthcare informatics and clinical quality improvement.

Healthcare organizations generate large amounts of information through electronic health records, clinical documentation, patient safety reports, laboratory systems, staffing records, and quality assessments.

However, the availability of this information does not guarantee its reliability or usefulness.

I see opportunities to apply data curation principles in areas such as:

- Clinical informatics
- Nursing quality improvement
- Patient safety analytics
- Clinical outcomes research
- Healthcare data governance
- Hospital readmission analysis
- Clinical decision support
- Responsible healthcare AI development
- Healthcare performance measurement

My goal is to combine healthcare domain knowledge with technical and analytical skills to contribute to the development of trustworthy data resources and responsible artificial intelligence applications.

This course has provided a foundation for understanding the responsibilities involved in preparing information that others can confidently use.

---

## 11. Before and After the Course

| Before the Course | After the Course |
|---|---|
| Data curation primarily meant cleaning and organizing data. | Data curation involves professional judgment throughout the data lifecycle. |
| Larger datasets appeared to offer greater value. | Dataset quality and fitness for purpose are more important than size alone. |
| Missing values were primarily viewed as technical problems. | Missing values require contextual interpretation. |
| Publicly available data appeared straightforward to reuse. | Public availability does not eliminate licensing, privacy, or ethical concerns. |
| Filtering was viewed mainly as a cleaning technique. | Filtering decisions can change demographic representation. |
| Documentation was primarily a supporting requirement. | Documentation is an essential part of the curated product. |
| AI performance was primarily associated with model capabilities. | Reliable AI also depends on trustworthy upstream data. |
| Project completion was the primary objective. | Reproducibility, transparency, and responsible reuse are equally important. |

---

## 12. Final Reflection

Looking back on this semester, I believe the most valuable outcome of this course was a change in how I approach data.

I now recognize that every dataset contains assumptions, limitations, and decisions that can influence the results of downstream analysis and artificial intelligence systems.

A responsible data curator must be willing to question these assumptions, acknowledge uncertainty, and communicate the consequences of decisions.

I also learned that professional competence is not demonstrated by claiming that every project was successful. It is demonstrated by recognizing what worked, identifying what did not work, understanding why problems occurred, and developing a plan for improvement.

As I continue my education in artificial intelligence and nursing, I intend to carry these principles into future academic projects and professional opportunities.

My objective is not simply to develop artificial intelligence systems that perform well, but to contribute to systems supported by reliable, well-documented, representative, and responsibly managed data.

Ultimately, this course reinforced a principle that I intend to carry throughout my career:

> Trustworthy artificial intelligence begins with trustworthy data, and trustworthy data begins with responsible human judgment.

---

## References

- ITAI 3375 – Curating Data for AI Optimization, Fall 2026 course materials.
- Macaraya, H. D. (2026). Improving Nursing Quality and Gathering Clinical Outcomes.
- Stanton, K., & Macaraya, H. D. (2026). Diabetes 130-US Hospitals: Audit and Curation Pilot.
- [Diabetes 130-US Hospitals Dataset](https://doi.org/10.24432/C5230J)
- [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/)

---

[Return to Main Portfolio](../README.md)
