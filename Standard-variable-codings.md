
## Turnout 

Unless noted "self-report", turnout in the CCES always uses the validated vote records (prefix `vv_` in cumulative).

Indicators can be created by 

```turnout = as.integer(vv_turnout_gvm == "Voted")```

thereby assigning `No Record of Voting` a 0. Although "no record" only means a voting voterfile record could not be found for that person, that is enough to call the voter a non-voter givendata limitations. 


Code 

## Party Identification

Default coding is to rely on three-point partisanship (pid3). Other definitions may code "leaning" Republicans/Democrats (who are coded as Independents in)

## Party Registration

About [half of states](http://centerforpolitics.org/crystalball/articles/registering-by-party-where-the-democrats-and-republicans-are-ahead/) record a party registration in their voter file. Therefore, `vv_party_gvm` indicates party only for those states. 

## Vote Choice 

For forecasting, use pre-election intent. For most other cases, it is ok to use the post-election self-report. 


Warnings

- Note that the cumulative file adds early vote vote records asked in the pre-election wave as the "voted" value, if no post-election response exists.
- Note some races (especially US House) may be uncontested by two major parties. 41 out of 435 US House races in 2018, for example, were not contested by two parties. The districts are often dropped in analysis because voters did not have a valid choice.
- Some states conduct a "top-two" election where essentially a general election can be contested by two candidates of the same party. Look out for California (e.g., Diane Feinstein and Maxine Waters won against a fellow Democrat in the general election), and Louisiana (the jungle primary, where more than two candidates can run, is done in November so the CCES records those).


## Race

Race is self-reported, sometimes from the panel. Hispanic identification is also asked separately in some years. 

## Gender

Gender is self-reported, with only Male and Female in the main question (follow-ups provided later).

## Education

Education is self-reported.