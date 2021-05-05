## Introduction

Folds in knitted fabrics are often used to achieve solutions for fully-fashioned garments, or to create bulging shapes or textures. The direction of knit is perpendicular to the direction of folds. To make knitted folded pressure sensors however, the folds need to be parallel to the knitting direction, allowing for placement of conductive yarn on fold lines and across the flat surfaces. Therefore I adapted the double bedded ‘Milano’ knitting pattern, resulting in rolling structures with spring-like movements. The basic knit mechanism of a Milano structure is to knit additional rows on one side of the fabric, creating more stitches on that side, eliciting a rolling behaviour. This knit structure is of robust quality and only lightly elastic compared to e.g. single jersey or rib structures. The rolling direction is determined by where the additional courses are placed; the fabric rolls toward the side with fewer courses, which optically appear longer. The side with the additional courses and therefore with more material to deal with, forms a convex curve of the roll. The more additional rows are knitted on one side, the stronger the rolling direction becomes.

![](https://github.com/Pleated-Electronics/Folding-Residencies-2020/blob/main/figures_making/Sample1_knitted_fig1.jpg)

_Figure 1: A folded knitted stretch sensor (unit of length: cm)_


### The Structure

Embedding a sensing element on the fold lines of this structure is achieved by using the same knitting techniques. I present a pressure sensor knitted with two types of conductive yarn: a highly conductive silver coated yarn acting as electrodes, and a piezoresistive yarn made with stainless steel. The silver yarn is knitted as single stitches on the front side, followed by the piezoresistive yarn integrated as double sided tuck stitches, and completed by another course of silver yarn on the back side, illustrated in Figure Xa. This three layer pressure sensor appears as one optical course with the piezoresistive layer sandwiched between the conductive layers.

![](https://raw.githubusercontent.com/Pleated-Electronics/Folding-Residencies-2020/main/figures_structure_illustrations/sample3_knitted_technical_visualisation.jpg)

_Figure 2: Vizualisation of the knitted sensor structure_


## Measurements

### Measurement set-up

The knitted structure was connected to one analog input of the microcontroller. The structure was measured over three stages, of which in the first the structure was relaxed, in the second it was lightly stretched to flatten it, and in the third it was stretched.

[![Sample 3, knitted](https://raw.githubusercontent.com/Pleated-Electronics/Folding-Residencies-2020/main/videos_measurements/videos_measurements_snapshots/sample3_knitted_snapshot.jpg)](https://vimeo.com/544970947?from=outro-local "Sample 3 - Click to Watch!")

Figure 9: Testing the knitted stretch sensor (click image to access video)

## Results

![](https://raw.githubusercontent.com/Pleated-Electronics/Folding-Residencies-2020/main/figures_R_measurements/static/sample3.jpg)

Figure 10: Static results from testing the knitted sensor.

Figure 10 clearly demonstrates the change in resistance over the three movement stages. Flattening and stretching the sample decreases R. For the change from non-stretching to stretching a progressive change of resistance can also be observed, indicating that more intermediate steps of resistance are measurable. From stretched to non-stretched state however, these progressive changes do not occur. We attribute this to the mechanical properties of this knitted structure, which takes a while to retract and therefore does not pick up the expected resistance change in this experiment. To change this effect, the sample could be moved at a slower pace during measurement.

## Discussion