## Background

In 2009, ALP leader Kevin Rudd took an NBN, the National Broadband Network, plan to a Federal Election. Costing $43B, the plan was to rollout fibre to 93% of Australian homes (FTTP), with the remainder covered by wireless and satellite services. Upon winning the 2009 election, NBN Co was formed, expert advice sought ([McKinsey](https://web.archive.org/web/20100511033523/http://www.dbcde.gov.au/broadband/national_broadband_network/national_broadband_network_implementation_study) 2010) and the plan commenced. By 2013, a new Coalition government was in place who modified the original plan, on advice from [Vertigan](https://www.communications.gov.au/departmental-news/independent-cost-benefit-analysis-nbn) (2014) to implement an MTM, multi-technology mix. This MTM would use existing HFC (pay-TV cable) where possible (2.3M house), copper for some 4M homes (FTTN), fibre in new estates (0.5M homes), and some 1.5M homes with FTTP (Ferrers 2016, Appendix 6; NBN Corporate Plan (2016). Wireless and Satellite services were the same as for the Rudd plan. This new plan was expected to rollout some six to eight years sooner than FTTP and be $30B cheaper (NBN 2016, Ferrers 2016, Table 4) than the original Rudd plan.

An extended discussion of the NBN and value is found at: [Ferrers](http://dx.doi.org/10.18080/ajtde.v4n2.55) (2016) in the Australian Journal of Telecommunications and the Digital Economy, June pre-election NBN Edition.

This case highlights how complex value can be, and showcases some visual tools to decipher the complexities of the many dimensions of value; the radar plot and Aster chart (or The Value Flower).


## Labor FTTP vs Coalition FTTN (MTM)
Summary of Value Dimensions found in Minister Speeches ([Fifield](http://www.mitchfifield.com/Media/Speeches/tabid/71/articleType/ArticleView/articleId/1136/SPEECH--CommsDay-Summit-2016.aspx
) (2016) and [Clare](http://www.jasonclare.com.au/media/speeches/2958-speech-from-sonny-bill-williams-to-the-fonz-how-malcolm-turnbull-made-a-mess-of-the-nbn-commsday-summit-sydney-)(2016)) and Expert Reports ([McKinsey](https://web.archive.org/web/20100511033523/http://www.dbcde.gov.au/broadband/national_broadband_network/national_broadband_network_implementation_study) (2010) and [Vertigan](https://www.communications.gov.au/departmental-news/independent-cost-benefit-analysis-nbn) (2014). Source: Ferrers (2016) Table 5, Appendix 9 - Minister's Speeches, Appendix 10 - Expert Reports.

<table>
<th>FTTP</th><th>FTTN/MTM</th>
<tr><td>
<br>* Equity of access (M)
<br>* Social/national benefits (X)
<br>* High use of data (X)
<br>* Fastest services / use (X)
<br>* Reliability of FTTP to deliver advertised speeds (M)
<br>* More services competition (X)
<br>* Internacional comparisons prefer FTTP (M)

</td><td>
* Flexible on which tech (MTM) (M)
<br>* Low business and public benefits (X)
<br>* Fast enough services to meet current needs, but congestion (M)
<br>* Fastest rollout to reach users quickly (M) / use years sooner (X)
<br>* Lower cost rollout (M)
<br>* Improve international rankings (M)
<br>* No new (future) needs/apps (X)
<br>* No WTP (willingness to pay) for highest speeds (X)
<br>* Rising costs, delay FTTN (M)
<br>* New tech increasing speed for users (FTTC) (M)


</td></tr></table>
<caption>Table 1: Minister(M) and Experts(X) value types</caption>

=> assess : need to compare to smartphones to see if:
- any new dimensions
- are universal dimensions cited; price, function, time, service/reliability
- any other issues to comment on...

## Tools to assess value
In Ferrers (2016), I introduced two graphical tools to showcase how multi-dimensions could be used to compare complex offerings:
- a [Radar plot](http://areff2000.github.io/d3-bubble-plot/radarPlot/), and
- an [Aster plot](http://areff2000.github.io/2016/05/16/valuing-fttn-fttp-aster-plot-multidimensional-and-weighted.html), or the Value Flower.

Need to explain the scales. Which is better - larger or smaller? Larger indicates more value. Where small, this means less value on that dimension. So (give examples)... in the radar chart... in the aster plot ...

What the radar plot shows is... what the aster plot shows is...

The radar plot compares two alternatives, in this case FTTP (shown in red) and FTTN (shown in yellow) on a number of dimensions. On some dimensions, one alternative is preferred, while on other dimensions the other alternative is preferred. The overall value is shown by the size of the radar shadow created by linking the scores on each dimension together. The larger the shadow, the greater the value.
<br>
<br> **Strengths**: you see all the dimensions together and the size of the radar shadow gives an impression of overall value. The shape creates an assessment of strengths and weaknesses for an alternative analysed. A radar plot can have any number of dimensions, since the circle can be split up in any number of dimensions. Much above 12 and it is likely less and less useful.
<br> **Weaknesses**: each dimension has the same weighting, so Minor and Major dimensions are treated equivalently. The Aster plot gets around this weakness.

![Figure 1: Radar Plot](http://telsoc.org/sites/default/files/styles/large/public/images/tja/55-511-1-sp.jpg?itok=VNYYDECF)
<caption>Figure 1: Radar Plot of FTTP vs FTTN - comparing outcomes on multiple value dimensions. The larger the shadow, the greater the value.
 </caption><br>
To insert this image:<br> 
`<iframe width="800" height="800" frameborder="0" scrolling="no" src="http://areff2000.github.io/d3-bubble-plot/radarPlot/"></iframe>`

You can create your own radar chart by changing the values in the html source which is [here](http://areff2000.github.io/d3-bubble-plot/radarPlot/).

![Figure 2: Aster Plot (Value Flower) ](http://telsoc.org/sites/default/files/styles/large/public/images/tja/55-513-1-sp.jpg?itok=alVop8O3)
![](http://telsoc.org/sites/default/files/styles/large/public/images/tja/55-512-1-sp.jpg?itok=SaRciO1l)
<caption>Figure 2: Aster Plot (Value Flower) of FTTP vs FTTN - comparing outcomes on multiple value dimensions. The larger the colour blocks, the greater the value, summarised by central overall score..</caption><br>

## Value Flower
The many petals of the aster plot seemed to me like petals on a flower. So I called the aster plot a 'Value Flower'.
The Value Flower is a multi-dimensional, dynamic value analysis tool. It uses two Aster charts to compare the value of two complex multi-dimensional value targets, in this case FTTN and FTTP broadband systems. The code and explanation for the Value Flower has a long term home at [figshare](https://doi.org/10.6084/m9.figshare.3425663.v1) and can be referenced as: Ferrers, R; Best, B; Abercrombie, P; Regetz, J (2016): Value Flower; a multi-dimensional dynamic value analysis tool. figshare.
[https://doi.org/10.6084/m9.figshare.3425663.v1](https://doi.org/10.6084/m9.figshare.3425663.v1)

Explain why dynamic...

### Use the Value Flower
To insert this image:<br> 
`<table>`
`<th>FTTP</th><th>FTTN</th>`
`<tr><td>`
`<iframe width="600" height="600" frameborder="0" scrolling="no" src="http://areff2000.github.io/d3-bubble-plot/valueFlower/indexFTTP.html"></iframe>`
`</td>`
`<td>`
`<iframe width="600" height="600" frameborder="0" scrolling="no" src="http://areff2000.github.io/d3-bubble-plot/valueFlower/indexFTTN.html"></iframe>`
`</td>`
`</tr>`
`<tr><td></table>`

### Assessing the value of an Aster plot / Value Flower
<br>**Strengths**: An Aster plot is multi-dimensional like a radar plot, but can assign a weighting to dimensions. You can see the weightings in the Key to Figure 2. This gives power and flexibility.
<br>**Weakness**: An Aster plot can only show one Value target at a time. This problem was solved by using a table to bring two images together. Each image was loaded from a different page. See Code above.

### Creating a visualisation of FTTN vs FTTP, using an Aster Plot.
(Perhaps in a box:) To amend the data, and play with the Aster Chart, you need the following files:
Download the files at: [https://github.com/areff2000/d3-bubble-plot/tree/gh-pages/valueFlower](https://github.com/areff2000/d3-bubble-plot/tree/gh-pages/valueFlower)
- **Stylesheet**: style.css | 
- **Data**: aster_dataFTTN.csv | aster_dataFTTP.csv
- **Javascript**: drawFTTN.js | drawFTTP.js
- **Html**: indexFTTN.html | indexFTTP.html