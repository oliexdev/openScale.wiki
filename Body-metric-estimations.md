The following body metric estimations are implemented in openScale, based on scientific publications.

## Body fat estimation

<table>
<tr>
<td><b>Author</b></td>
<td><b>Publication</b></td>
<td><b>Formula</b></td>
</tr>
<tr>
<td>Deurenberg et al. (1991)</td>
<td>"Body mass index as a measure of body fatness: age- and sex-specific prediction formulas" in British Journal of Nutrition vol 65, Issue 2 pp. 105-114</td>
<td> 
Male: (BMI * 1.2) + (AGE * 0.23) - 16.2 <br>
Female: (BMI * 1.2) + (AGE * 0.23) - 5.4
</td>
</tr>
<tr>
<td>Deurenberg (1992)</td>
<td>"The  assessment  of  body  composition:  use  and
misuse" Annual report Nestle Foundation, 35 - 72</td>
<td> AGE >= 16: (1.2 * BMI) + (0.23 * AGE) - (10.8 * isMale) - 5.4 <br>
AGE < 16: (1.294 * BMI) + (0.20 * AGE) - (11.4 * isMale) - 8.0</td>
</tr>
<tr>
<td>Eddy et al. (1976)</td>
<td>Found in "Research into Obesity" Compiled by James W, Research into Obesity, HMSO 1976, p9. ISBN 11 450034 7</td>
<td> Male: (1.281* BMI) - 10.13 <br>
Female: (1.48* BMI) - 7.0</td>
</tr>
<tr>
<td>Gallagher et al. [non-Asian] (2000)</td>
<td>"Healthy percentage body fat ranges: an approach for developing guidelines based on body mass index" in American Society for Clinical Nutrition</td>
<td> non-Asian male: 64.5 - 848.0 * (1.0 / BMI) + 0.079 * AGE - 16.4 + 0.05 * AGE + 39.0 * (1.0f / BMI) <br>
non-Asian female: 64.5 - 848.0 * (1.0f / BMI) + 0.079 * AGE</td>
</tr>
<tr>
<td>Gallagher et al. [Asian] (2000)</td>
<td>"Healthy percentage body fat ranges: an approach for developing guidelines based on body mass index" in American Society for Clinical Nutrition</td>
<td>Asian male: 51.9 - 740.0 * (1.0 / BMI) + 0.029 * AGE<br>
Asian female: 64.8 - 752.0 * (1.0f / BMI) + 0.016 * AGE</td>
</tr>
</table>

## Body water estimation

<table>
<tr>
<td><b>Author</b></td>
<td><b>Publication</b></td>
<td><b>Formula</b></td>
</tr>
<tr>
<td>Behnke et al. (1963)</td>
<td>"ANTHROPOMETRIC EVALUATION OF BODY COMPOSITION THROUGHOUT LIFE" in Annals of the New York Academy of Sciences vol 110</td>
<td> 
Male: 0.72 * (0.204 * BODY_HEIGHT^2) / 100.0 <br>
Female: 0.72 * (0.18 * BODY_HEIGHT^2) / 100.0
</td>
</tr>
<tr>
<td>Delwaide-Crenier et al. (1973)</td>
<td>"Body potassium as related to lean body mass measured by total water determination and by anthropometric method" in Human Biology 45, 509-526</td>
<td> 0.72 * (-1.976 + 0.907 * WEIGHT)</td>
</tr>
<tr>
<td>Hume & Weyers (1971)</td>
<td>"Relationship between total body water and surface area in normal and obese subjects" in J Clin Path. 1971; 24: 234-238</td>
<td> Male: (0.194786 * BODY_HEIGHT) + (0.296785 * WEIGHT) - 14.012934<br>
Female: (0.34454 * BODY_HEIGHT) + (0.183809 * WEIGHT) - 35.270121</td>
</tr>
<tr>
<td>Lee, Song, Kim, Lee et al. (2001)</td>
<td>"Assessment of total body water from anthropometry‐based equations using bioelectrical impedance as reference in Korean adult control and haemodialysis subjects" in Nephrology Dialysis Transplantation, Volume 16, Issue 1, 1 January 2001, Pages 91–97</td>
<td> Male: -28.3497 + (0.243057 * BODY_HEIGHT) + (0.366248 * WEIGHT) <br>
Female: -26.6224 + (0.262513 * BODY_HEIGHT) + (0.232948 * WEIGHT)</td>
</tr>
</table>

## Lean body mass estimation

<table>
<tr>
<td><b>Author</b></td>
<td><b>Publication</b></td>
<td><b>Formula</b></td>
</tr>
<tr>
<td>Boer (1984)</td>
<td>"Estimated lean body mass as an index for normalization of body fluid volumes in humans" in Am J Physiol. 1984 Oct;247(4 Pt 2):F632-6.</td>
<td> 
Male: (0.4071 * WEIGHT) + (0.267 * BODY_HEIGHT) - 19.2 <br>
Female: (0.252 * WEIGHT) + (0.473 * BODY_HEIGHT) - 48.3
</td>
</tr>
<tr>
<td>Hume (1966)</td>
<td>"Prediction of lean body mass from height and weight" in J Clin Pathol. 1966 Jul;19(4):389-91.</td>
<td>
Male: (0.32810 * WEIGHT) + (0.33929 * BODY_HEIGHT) - 29.5336 <br>
Female: (0.29569 * WEIGHT) + (0.41813 * BODY_HEIGHT) - 43.2933</td>
</tr>
<tr>
<td>Weight - Body fat</td>
<td>Set lean body mass by subtracting the measured/estimated body fat from the weight.</td>
<td>WEIGHT - BODY_FAT</td>
</tr>
</table>

## Normal ranges

openScale judges values against a normal range (shown as colors and a gauge in the overview). The defaults depend on age and sex:

<table>
<tr>
<td><b>Type</b></td>
<td><b>Default</b></td>
<td><b>Source</b></td>
</tr>
<tr>
<td>BMI</td>
<td>Ages 5–18: per year and sex<br>Adults: 18.5–25</td>
<td><a href="https://www.who.int/tools/growth-reference-data-for-5to19-years/indicators/bmi-for-age">WHO growth reference (5–19 years)</a>, <a href="https://www.cdc.gov/bmi/adult-calculator/bmi-categories.html">CDC adult BMI categories</a></td>
</tr>
<tr>
<td>Weight</td>
<td>Weight at a normal BMI (see above) for the user's height</td>
<td>WEIGHT = BODY_HEIGHT² × BMI range</td>
</tr>
<tr>
<td>Body fat, fat caliper</td>
<td>Body fat at a BMI of 18.5–25 for the exact age and sex, from 18 years:<br>%BF = 64.5 − 848/BMI + 0.079 × age − 16.4 × sex + 0.05 × sex × age + 39.0 × sex/BMI (sex = 1 for men, 0 for women)<br>e.g. 30 years: women 21–33 %, men 8–20 %</td>
<td>Gallagher et al. (2000), "Healthy percentage body fat ranges: an approach for developing guidelines based on body mass index" in Am J Clin Nutr 72: 694–701, equation 5 (white and African American adults)</td>
</tr>
<tr>
<td>Body water</td>
<td>73.2 % of the fat-free mass at the normal body fat range:<br>0.732 × (100 − body fat high) … 0.732 × (100 − body fat low)</td>
<td>Pace & Rathbun (1945), "Studies on body composition III" in J Biol Chem 158: 685–691</td>
</tr>
<tr>
<td>Muscle mass</td>
<td>Age bands per sex, 18–88 years</td>
<td>Janssen et al. (2000), "Skeletal muscle mass and distribution in 468 men and women aged 18–88 yr" in J Appl Physiol 89: 81–88</td>
</tr>
<tr>
<td>Lean body mass</td>
<td>Age bands per sex (P25–P75), 18–88 years</td>
<td>Italian reference values, DOI: 10.26355/eurrev_201811_16415</td>
</tr>
<tr>
<td>Waist</td>
<td>Below 94 cm (men), 80 cm (women)</td>
<td>International Diabetes Federation (2006), cut-offs for Europids</td>
</tr>
<tr>
<td>WHR</td>
<td>Below 0.90 (men), 0.85 (women)</td>
<td>WHO (1999), definition of the metabolic syndrome; listed in Table A1 of the <a href="https://www.who.int/publications/i/item/9789241501491">WHO report "Waist circumference and waist–hip ratio"</a> (2011)</td>
</tr>
<tr>
<td>WHtR</td>
<td>Age bands, upper limit rising from 0.5 (up to 40 years) to 0.6 (from 51 years)</td>
<td></td>
</tr>
<tr>
<td>Visceral fat</td>
<td>1–12</td>
<td>Tanita visceral fat rating (1–12 healthy, 13–59 excess)</td>
</tr>
</table>

You can also pick one of these formulas instead:

<table>
<tr>
<td><b>Type</b></td>
<td><b>Formula</b></td>
<td><b>Normal range</b></td>
<td><b>Source</b></td>
</tr>
<tr>
<td>BMI, weight</td>
<td>Age-adjusted BMI</td>
<td>19–24 (19–24 years), 20–25 (25–34), 21–26 (35–44), 22–27 (45–54), 23–28 (55–64), 24–29 (65+); not defined below 19 years</td>
<td>National Research Council (1989), "Diet and Health: Implications for Reducing Chronic Disease Risk"</td>
</tr>
<tr>
<td>BMI, weight</td>
<td>BMI for Asian populations</td>
<td>18.5–23 for adults</td>
<td>WHO Expert Consultation (2004), "Appropriate body-mass index for Asian populations and its implications for policy and intervention strategies" in Lancet 363: 157–163</td>
</tr>
<tr>
<td>BMI, weight</td>
<td>BMI for children (IOTF)</td>
<td>Ages 2–17: international cut-offs per year and sex that lead to 18.5 and 25 at 18 years; adults 18.5–25</td>
<td>Cole & Lobstein (2012), "Extended international (IOTF) body mass index cut-offs for thinness, overweight and obesity" in Pediatric Obesity 7: 284–294</td>
</tr>
<tr>
<td>Body fat, fat caliper</td>
<td>Body fat at normal BMI, Asian populations</td>
<td>Women: %BF = 64.8 − 752/BMI + 0.016 × age<br>Men: %BF = 51.9 − 740/BMI + 0.029 × age<br>at BMI 18.5–25, from 18 years; e.g. 30 years: women 25–35 %, men 13–23 %</td>
<td>Gallagher et al. (2000), "Healthy percentage body fat ranges: an approach for developing guidelines based on body mass index" in Am J Clin Nutr 72: 694–701, equations 6 and 7 (Asian adults, measured in Japan)</td>
</tr>
<tr>
<td>Body water</td>
<td>Water at normal body fat, Asian populations</td>
<td>0.732 × (100 − body fat) with the Asian body fat range above</td>
<td>Pace & Rathbun (1945), Gallagher et al. (2000)</td>
</tr>
<tr>
<td>Lean body mass</td>
<td>Fat-free mass index</td>
<td>BODY_HEIGHT² × 16.7–19.8 (men) or 14.6–16.8 (women), adults</td>
<td>Kyle et al. (2003), "Body composition interpretation: contributions of the fat-free mass index and the body fat mass index" in Nutrition 19: 597–604</td>
</tr>
<tr>
<td>Waist</td>
<td>Waist for Asian populations (IDF)</td>
<td>Below 90 cm (men), 80 cm (women); South Asians, Chinese and Japanese</td>
<td>International Diabetes Federation (2006), ethnic-specific cut-offs</td>
</tr>
<tr>
<td>Waist</td>
<td>Waist (NCEP ATP III)</td>
<td>Below 102 cm (men), 88 cm (women)</td>
<td>NCEP Adult Treatment Panel III (2001) in JAMA 285: 2486–2497</td>
</tr>
<tr>
<td>WHtR</td>
<td>Waist under half your height (NICE)</td>
<td>0.4–0.5 for adults</td>
<td><a href="https://www.nice.org.uk/guidance/ng246">NICE guideline NG246</a> (recommendation from 2022)</td>
</tr>
</table>

To change the evaluation of a type, open *Settings → Measurement Types*, select the type and tap *Evaluation*. There you can pick a formula or define your own ranges per age group, for everyone or per sex. A scale may bring its manufacturer's ranges; they apply to measurements of that scale unless you chose your own.

### Plausible values

Values outside a plausible range are flagged with a warning icon. Readings from a Bluetooth scale outside it are dropped, manual entries are refused, and a CSV import keeps them but writes a warning to the log. The ranges are wide on purpose: weight 1–600 kg, body fat 1–75 %, body water 20–85 %, muscle 5–90 %, protein up to 100 %; everything else must be above zero. A scale can set its own range for the values it measures.

