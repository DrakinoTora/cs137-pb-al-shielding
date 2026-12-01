# Cs-137 Shielding Study (Cikande)

A Jupyter notebook that sizes a two-layer **lead (Pb) + aluminium (Al)** hemispherical shield over a Cs-137 spill, and compares the material cost of different thickness combinations.

The study is motivated by the Cs-137 contamination found in 2025 at the Modern Cikande Industrial Estate, Serang, Banten, Indonesia. The 33 mSv/h used here corresponds to the [33,000 µSv/h reported for one location](https://www.metrotvnews.com/read/bzGCRd3v-paparan-cesium-137-di-cikande-capai-875000-kali-radiasi-alam-menteri-lingkungan-hidup-alarm-keras-bagi-indonesia). Everything else (spill area, geometry, prices) is an assumption of this study.

> [!IMPORTANT]
> This is a simplified study model (see [Limitations](#limitations)). It has not been validated against measurements or transport simulations and must not be used for real radiation protection decisions.

## Result

With the assumed prices, the cheapest composition is **lead only**:

| Quantity | Value |
|---|---|
| Source activity | 11.5 Ci |
| Pb thickness | 9.7 cm |
| Al thickness | 0 cm |
| Shield mass | about 2.6 t |
| Material cost | about Rp 83 million |

For comparison, an aluminium-only shield needs about 75 cm, weighs about 11.9 t and costs about Rp 3.0 billion. Total cost falls steadily as lead replaces aluminium.

## Repository contents

| File | Description |
|---|---|
| `shielding.ipynb` | Dose model, thickness search, cost comparison and plots (comments in Indonesian) |
| `koefisien_atenuasi_Al_Pb.csv` | Taylor buildup factor coefficients for Al and Pb, 0.5–10 MeV |

## Problem setup

| Parameter | Value |
|---|---|
| Source | Uniform disk on the ground, area 1 m² (radius 0.564 m) |
| Photon energy | 0.662 MeV |
| Measurement point | 1 m above the centre of the spill |
| Measured dose rate | 33 mSv/h, minus 0.001 mSv/h background |
| Conversion used | 1 mSv ≈ 0.1 R (approximation) |
| Gamma constant (Cs-137) | 0.33 R·m²/(Ci·h) |
| Mass attenuation coefficient | Al 0.074, Pb 0.1111 cm²/g |
| Target dose rate | 2.5 × 10⁻⁵ R/h |
| Shield | Hemispherical shell: Pb inside, Al outside |
| Densities | Al 2.7 g/cm³, Pb 11.34 g/cm³ |
| Prices assumed | Al Rp 250,000/kg, Pb Rp 32,000/kg (no source given) |

The target is half of an hourly limit derived from 1 mSv per year spread over 2000 hours.

## Method

1. **Source strength** from the unshielded dose rate of a disk source:

   $$\dot X = \frac{\Gamma A}{R^2}\ln\left(1+\frac{R^2}{a^2}\right)$$

   where $A$ is activity, $\Gamma$ the gamma constant, $R$ the disk radius and $a$ the height of the measurement point.

2. **Buildup factor**, Taylor form, with $\mu x$ the shield thickness in mean free paths:

   $$B(\mu x) = A_T e^{-\alpha_1 \mu x} + (1-A_T)\, e^{-\alpha_2 \mu x}$$

   The coefficients are linearly interpolated to 0.662 MeV, which avoids the oscillation of a high-order polynomial. The notebook evaluates $B$ at the normal thickness $x$.

3. **Shielded dose rate**, integrating over the disk:

   $$\dot X_s = \frac{2\pi\,\Gamma A}{S}\int_0^{\theta_{max}} B\, e^{-\mu x \sec\theta}\tan\theta\, d\theta$$

   where $S$ is the source area and $\theta_{max} = \arctan(R/a)$. It is evaluated with the trapezoidal rule, using the linear attenuation coefficient $\mu = (\mu/\rho)\,\rho$.

4. **Thickness search:** for each Pb thickness (0.1 cm steps), the dose rate behind the lead is converted to an equivalent source strength, then the smallest Al thickness (0.1 cm steps) that reaches the target is found. This treats the two layers' transmission factors as independent.
5. **Cost:** compute hemispherical shell volumes, mass and price for each combination, then pick the cheapest.

### Data file

Columns: `Material, Energy (MeV), A, alpha1, alpha2`, at 0.5, 1, 2, 3, 4, 6, 8 and 10 MeV. Note that the `alpha1` column holds **−α₁** of the formula above, while `alpha2` holds α₂. The notebook handles this sign correctly.

## How to run

```bash
git clone https://github.com/DrakinoTora/cikande-cs137-shielding.git
cd cikande-cs137-shielding
pip install numpy scipy pandas matplotlib jupyter
jupyter notebook shielding.ipynb
```

Run all cells from the repository folder (the CSV is loaded by relative path). The notebook runs in a few seconds and prints tables of the 97 Pb/Al combinations, followed by the cheapest one.

## Limitations

- **Two-layer approximation.** Each layer is attenuated separately. A single integral with the combined exponent and the product of both buildup factors along the slant path gives dose rates about 10–19% above the target for the mixed combinations spot-checked. The lead-only result is not affected.
- **Slab dose model, hemispherical volume.** Attenuation assumes flat layers, while mass and cost assume a hemispherical shell.
- **Measurement point inside thick shields.** The inner radius is 0.564 m, so combinations with total thickness above about 43.6 cm (Pb up to 5.6 cm) extend beyond the 1 m dose point. The lead-only result does not.
- **Buildup at normal thickness** instead of the slant path $x\sec\theta$. For the single-material cases the difference is under 1 cm.
- Air attenuation and ground scatter are ignored.
- The material prices have no stated source or date.
- The 1 mSv ≈ 0.1 R conversion is approximate.

## Possible improvements

- Treat both layers in one integral with a justified multilayer buildup rule.
- Define the dose point relative to the shield's outer surface.
- Validate against a Monte Carlo transport code such as OpenMC.
