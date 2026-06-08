# AI-Supported Sourcing Intelligence

## Executive Summary

This project analyzes a fictional sourcing and recruitment dataset to identify funnel performance, conversion patterns, candidate signals and practical recommendations for recruiters.

The goal is to support recruiter decision-making by answering five main questions:

- Which sourcing strategies convert best?
- What signals indicate a higher chance of advancing?
- When is it worth persisting with a candidate?
- When is there a low probability of conversion?
- Are there relevant patterns among channels, recruiters or profiles?

## Approach

I structured the analysis as a recruiter decision-support exercise, not only as a reporting exercise.

The analysis was organized into five layers:

1. Funnel and conversion analysis.
2. Source channel performance.
3. Recruiter and candidate profile segmentation.
4. Candidate signal analysis.
5. AI-supported note classification and recruiter recommendations.

This structure was chosen because sourcing performance should not be evaluated only by final hires. A good recruitment analysis should also identify where candidates drop off, which channels generate quality candidates, and which signals help recruiters prioritize effort.

## Key Decisions

- I analyzed conversion at multiple funnel stages instead of looking only at final hires.
- I compared sourcing channels by both volume and conversion to avoid overvaluing small samples.
- I interpreted recruiter-level metrics carefully because recruiters may work on different roles, seniority levels and hiring contexts.
- I treated missing dates as expected when candidates did not reach later funnel stages.
- I kept the AI component explainable and recruiter-facing instead of using a black-box model.

## Key Insights

The dataset contains 601 candidates. The overall hire rate was 8.2%, with 49 hires from the analyzed pipeline.

The main funnel bottleneck appears after candidates complete the technical test and before an offer is sent. Test taken to offer sent converted at 30.8%, while offer sent to hired converted at 79.0%. This suggests that the main opportunity may not be simply increasing top-of-funnel volume, but improving late-stage calibration, role fit validation, hiring manager alignment or post-test decision criteria.

From a source channel perspective, Github, Inbound and Hunting showed the strongest initial hire rates. However, these channels should not be considered automatically superior without considering volume, role mix, seniority mix and candidate quality.

Candidate-level signals such as evaluation scores, experience, engagement and funnel progression were useful for prioritization. Hired candidates tended to have stronger evaluation and priority scores than non-hired candidates.

Recruiter-level differences were analyzed, but interpreted carefully. Raw recruiter comparisons may be affected by role complexity, source mix, seniority mix and hiring manager expectations.

## Applied Use of AI

AI was used as a support layer throughout the project.

The main uses were:

- structuring the analytical approach;
- generating and refining hypotheses;
- supporting the taxonomy for recruiter notes classification;
- transforming insights into practical recommendations;
- improving clarity of communication.

The recruiter notes classification turned unstructured notes into simple themes such as technical signal, behavioral signal, salary concern, engagement signal, timing issue, role fit signal and manager signal.

This AI-supported step was used to support analysis and prioritization, not to automate hiring decisions.

In a real production environment, I would improve this component with a controlled taxonomy, human validation, confidence scores, bias checks and audit logs.

## Recruiter Recommendations

1. Review the post-test to offer decision stage. The largest bottleneck appears between technical test completion and offer sent. This stage should be reviewed with recruiters and hiring managers.
2. Prioritize strong channels selectively. Github, Inbound and Hunting showed strong initial performance, but sourcing investment should also consider role mix, seniority mix and candidate quality.
3. Use candidate signals for prioritization. Candidates with stronger evaluation scores, relevant experience, engagement and late-stage progression should receive more active recruiter attention.
4. Apply a persistence framework. Recruiters should actively prioritize high-signal candidates, nurture strong profiles with timing or engagement risk, follow up once with moderate-signal candidates, and deprioritize low-signal candidates.
5. Use recruiter notes as structured insight. Recruiter notes can reveal qualitative patterns that are not visible in structured fields. AI-supported classification can make these patterns easier to analyze.

## Limitations and Next Steps

This analysis has some limitations:

- The dataset is fictional and relatively small.
- The candidate priority score is an explainable heuristic, not a production-ready predictive model.
- Recruiter-level comparisons may be affected by role mix, seniority mix, source mix and hiring manager context.
- The recruiter notes classification is simplified and would need validation in a real environment.
- The analysis does not include compensation expectations, detailed interview feedback or offer acceptance reasons.

Recommended next steps:

- Validate the findings with recruiters and hiring managers.
- Review post-test decision criteria and hiring manager calibration.
- Add richer rejection and interview feedback data.
- Improve AI-supported note classification with human validation.
- Test whether the candidate priority score improves recruiter productivity in practice.
