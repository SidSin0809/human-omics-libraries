# Methodology

## Sample preparation and acquisition

Volumes are per 100 mg tissue, 100 µL serum, or one pellet from a 100 mm cell culture.

1. Add 2 mL methanol precooled to −20 °C. Vortex and bath-sonicate at 4 °C. Add 8.33 mL MTBE, vortex, and bath-sonicate at 4 °C. Add 0.5 mL methanol and 2.1 mL water, vortex, and centrifuge at 4,000 × g for 30 minutes at 4 °C. Collect the two layers separately.
2. Re-extract the pellet at 4 °C with 3 mL methanol and then 5.2 mL MTBE, vortexing and bath-sonicating after each addition. Add 1 mL methanol and 4.8 mL water, vortex, and centrifuge. Pool the two MTBE-rich layers together and the two aqueous-rich layers together. Lyophilize each pool separately.

LC flow was 0.2–0.4 mL/min with positive and negative ESI and time-of-flight detection. Mobile-phase additives were 10 mM ammonium formate in both modes and 0.125% formic acid in positive mode.

## Library construction

- **Evidence.** Record chemical identity, native human specimen occurrence, and biological origin separately. Keep the structural resolution supported by the source. Link the source record and evidence in each row.
- **Fraction preference.** Use RDKit, Open Babel, and CDK descriptors at supported structure resolutions. `Phase Search Priority` guides searches in the pooled fractions. Measured recovery requires paired-fraction data.
- **Mass and identifiers.** `Neutral Mass` is the neutral monoisotopic formula mass in daltons, rounded to nine decimal places. `Compound Id` is a stable project identifier. ESI adduct masses are theoretical. The same-mass count includes the row itself and applies within its CSV. [NIST isotope data](https://physics.nist.gov/cgi-bin/Compositions/stand_alone.pl?ascii=ascii2&ele=&isotype=some)

## Source databases

[HMDB](https://hmdb.ca/) · [SwissLipids](https://doi.org/10.1093/bioinformatics/btv285) · [MiMeDB](https://mimedb.org/) · [LIPID MAPS](https://doi.org/10.1093/nar/gkad896)
