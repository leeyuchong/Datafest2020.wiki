# An Analysis of Fall Semester Plans of U.S Universities

By Adam Chapnik; Anish Kumthekar; Yixiao (Carl) Cao; Ha Bui; Jason Lee

NOTE: The code in this repository is provided for reference and depends on the output given by sections in the other documents. 

## Motivation
The COVID-19 pandemic has posed multifaceted socio-economic disruptions, among which education discontinuance has threatened to both halt personal intellectual and societal progresses as well as aggravating systemic inequalities. College students are especially concerned about their institutions’ future plan for admission and operation. For many, deciding to continue their education without being able to physically interact with their instructors and peers can incur tremendous financial losses. In this study, we attempt to establish a linear model to predict the probability of reopening in the Fall semester of 2020 among higher education institutions in the U.S. using institutional characteristics such as financial resources and geographical/socio-economic backgrounds, among others, as explanatory variables. 

## Key Findings
Our initial hypothesis of tying the sentiment score to the plans of the college, did not end up being a useful avenue, because schools that were going online, actually tended to issue more positive sentiment statements. Thus, sentiment score wasn’t a significant predictor in our final model. Similarly although multinomial logistic regression was an option to consider, when we think of the group effect, affecting every variable we needed to use the multilevel model. The significant predictors for the model were number of applications per year, endowment in $, whether students were required to stay on campus, whether board provided, number of locations the students are from, student-faculty ratio, Covid-19 cases in the county, average staff salary, salary outlays for librarians, management and social service. And finally, using the random intercept model, we get the appropriate coefficients for these predictors based on group stage: state.

## Concluding Remarks
The model informed us that schools are heavily subject to states’ financial support, while students’ demographics (foreigners or native). Researchers have concurred that large and/or private schools were more likely to weather the disruption, while smaller and/or public schools whose incomes depend primarily on domestic students.

## Sentiment Analysis

## Multinomial Logistic Regression

## Multi-level Multiple Linear Regression

## Mixed Model

