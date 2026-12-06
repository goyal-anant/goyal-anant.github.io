---
title: "Will 5G give my grandfather cancer?"
subtitle: "What the physics and 30 years of data say about phone radiation."
abstract: >-
  TODO, after the draft settles.
---
A while ago my grandfather, Baba, asked me in Hindi: *"Beta, tu engineer hai to ek baat bata: ye phone ke radiation se cancer hota hai kya?"* i.e. you are an engineer, so tell me one thing: does the radiation from these phones cause cancer? And then a few more questions came: the towers on the roofs, this new 5G, the phone that sleeps next to his bed.

I work with antennas, so here is the answer up front: no. The physics gives no way for the radio waves from a phone or a tower to cause cancer at the power they run at, and 30 years of data on people agree. In this post I will show why, with my own simulations and with the studies that followed hundreds of thousands of people for many years.

## What "radiation" means

The word does most of the scaring. 'Radiation' brings to mind Chernobyl and X-ray rooms with lead walls, but in physics it means energy that travels: the light from a bulb is radiation, the heat from a stove is radiation, and so is the signal from a phone.

What makes X-rays and gamma rays dangerous is how the energy comes: in packets, called photons, and the energy of one packet is

$$
E = hf,
$$

where $$h = 6.626 \times 10^{-34}$$ J s is Planck's constant and $$f$$ is the frequency. A photon with enough energy can knock an electron out of a molecule; that is called *ionising*, and an ionised molecule in a cell can break DNA. For water, the main thing we are made of, this takes 12.6 eV.[^nist] Below that, a photon can shake a molecule or warm it, but it cannot break it apart.

Now let us put a phone on the same scale. At 900 MHz, a 4G band in India,

$$
E = \frac{(6.626 \times 10^{-34})(9 \times 10^{8})}{1.602 \times 10^{-19}}\ \text{eV} = 3.7 \times 10^{-6}\ \text{eV},
$$

i.e. about 3.4 million times too small to ionise water. Even the random jiggle of molecules at body temperature, $$k_B T = 0.027$$ eV at 37 °C, is 7,000 times bigger than one phone photon. Our own body heat shakes our DNA harder than the phone does, all day, every day.

{% include phone-radiation/photon_ladder.svg %}

*Figure 1. Energy of one photon, on a log scale, for phone and 5G frequencies, compared with body heat ($$k_B T$$ at 37 °C), red light, a 254 nm germicidal UV lamp, and the 12.6 eV needed to knock an electron off a water molecule.[^nist] Photon energy is $$E = hf$$; values computed here.*

Can many small photons add up to one big kick? No. At any power a phone or a tower can reach, ionisation is a one-photon event: a molecule hit by a million photons of $$10^{-6}$$ eV, one after the other, just gets a little warmer. This is why light from a red bulb, however bright, does not give you a sunburn, but a little UV does.

So, the first myth goes: phone radiation is not 'radiation' in the nuclear sense. It is light's cousin, at a much lower frequency.

## Higher frequency, shallower bite: 5G

The worry with 5G goes like this: 5G runs at higher frequencies, higher frequency means more energy, so 5G must be worse. The first part is right and the rest falls apart.

India's 5G runs mostly at about 3.5 GHz, and a few networks in the world use 26 to 28 GHz ('millimetre wave'). At 28 GHz a photon carries $$1.2 \times 10^{-4}$$ eV. That is 31 times more than at 900 MHz, and still about 100,000 times short of ionising (Figure 1).

What does change with frequency is how deep the wave goes. Our tissue is mostly salty water, which is a lossy material for radio waves: the wave drives the ions and the water molecules back and forth, they rub against their neighbours, and the energy turns into heat. The higher the frequency, the faster the energy gets used up, and the shallower the wave reaches. For the post I computed this from the measured electrical properties of tissue.[^gabriel]

{% include phone-radiation/depth.svg %}

*Figure 2. Depth at which the absorbed power falls to 1/e (37%) of its value at the surface, for skin, muscle and fat, from 0.5 to 100 GHz. Computed from the tissue model of Gabriel et al.[^gabriel] Dashed lines: 900 MHz (4G), 3.5 GHz (5G), 28 GHz (5G millimetre wave).*

At 900 MHz the power reaches about 2 cm into skin or muscle before it drops to 37%. At 3.5 GHz it is about 8 mm, and at 28 GHz it is under half a millimetre. So, millimetre-wave 5G does not even get past the skin.

To check this with a real simulation, I set up a flat stack of skin (1.5 mm), fat (3 mm) and muscle in CST Studio Suite, the software I use for antennas in the lab, and shone a 28 GHz plane wave on it at the strongest level the international guidelines allow for local exposure, i.e. 30.5 W/m² averaged over 4 cm².[^icnirp]

{% include phone-radiation/skin28.svg %}

*Figure 3. Heat deposited per kilogram of tissue against depth, for a 28 GHz plane wave at 30.5 W/m², the ICNIRP local reference level for the general public at 28 GHz.[^icnirp] Dots: simulated in CST Studio Suite 2024; line: analytic solution for the same layers. Tissue properties from Gabriel et al.[^gabriel] Layer thicknesses are typical values, not one person's.*

Almost all the heat lands in the top millimetre of skin, and the simulation sits right on the hand calculation. About 54% of the incoming power is absorbed and the rest bounces off; that comes to 16.4 W/m² in the skin, under the 20 W/m² that the guidelines set as the actual limit.[^icnirp] What 5G does at its worst is warm the outer layer of skin a little, the same thing the sun does, minus the UV.

## What the phone does to your head

The tower is far away, but the phone is pressed against your ear, so for the head the phone is the main source. Here the number that matters is the *specific absorption rate* (SAR): the power absorbed per kilogram of tissue, in W/kg. The international limit for the head is 2 W/kg, averaged over any 10 g of tissue;[^icnirp] India uses 1.6 W/kg over 1 g, taken from the US rule.[^sar-india]

To see what this looks like inside a real head, I put a simple antenna, a half-wave dipole, 10 mm from the ear of 'Hugo', a voxel model of an adult man that comes with CST and is built from the US Visible Human scans, and fed it 0.2 W. That is the most a 4G phone in the usual power class sends out (23 dBm), and a phone only goes that high when the signal is weak; most of the time it sends far less. TODO: source 23 dBm (3GPP power class 3) and check n78 (power class 2 is 26 dBm).

{% include phone-radiation/sar_map.svg %}

*Figure 5. SAR (heat absorbed per kilogram) averaged over 10 g, in a vertical slice through the head at the point of highest SAR, for a half-wave dipole at 900 MHz, 10 mm from the left ear, radiating 0.2 W. Simulated in CST Studio Suite 2024 with the Hugo voxel model (CST Bio Models, from the Visible Human male), tissue properties at 900 MHz from CST's library. Each shade is a step of about 2 to 2.5 times.*

The energy goes in at the ear and fades fast: the peak, 0.60 W/kg over 10 g (1.29 W/kg over 1 g), sits in the ear and the skin next to it, and a few centimetres in, the SAR has dropped by ten times. Both numbers are under the limits, and this is a bare antenna at full power, as close to the ear as a phone gets. TODO: compare with published SAR of real phones.

What does 0.6 W/kg do? It warms. Studies that model the heat flow in the head find that each W/kg of 10 g SAR raises the local temperature by 0.11 to 0.27 °C after the head settles, and the brain by 0.1 °C or less.[^icnirp] So, our phone at full power warms the ear by about 0.1 °C and the brain by less than 0.06 °C. Even at the 2 W/kg limit the rise is under about 0.5 °C, while the guidelines treat a 2 °C rise in the head as the first sign of harm and keep a factor of 10 below it.[^icnirp]

At 3.5 GHz, the 5G band in India, the same dipole at the same 0.2 W gives a different answer.

{% include phone-radiation/sar_map_35.svg %}

*Figure 6. Same as Figure 5, for a half-wave dipole at 3.5 GHz, 10 mm from the left ear, radiating 0.2 W. Tissue properties at 3.5 GHz from the tissue model of Gabriel et al.,[^gabriel] mixed per tissue as CST does. Same shades as Figure 5.*

The peak is now 2.6 W/kg over 10 g and 4.7 W/kg over 1 g, i.e. above both limits. The reason is Figure 2: at 3.5 GHz the wave reaches about 8 mm instead of 2 cm, so about the same power lands in a quarter of the tissue. So, a bare antenna pressed to the ear at full power, sending all the time, breaks the limit at 3.5 GHz.

Does that mean a 5G phone breaks it? No. A phone has to pass a SAR test before it is sold (TODO source: DoT/TEC SAR testing rule), and the limit is an average over 6 minutes,[^icnirp] while a real phone almost never sends at full power for 6 minutes straight. TODO: source the rest (antenna position in real phones, uplink share of time in 5G TDD, power class at n78, published SAR of real 5G phones).

And even this worst case is a warming of the ear: with 0.11 to 0.27 °C per W/kg,[^icnirp] 2.6 W/kg gives at most 0.7 °C at the ear and under 0.3 °C in the brain, against the 2 °C the guidelines treat as the first sign of harm.

## The tower and the phone in your hand

TODO: after Anant's measurements. Inverse square; power density at 6 spots vs the limits; widget. Myths: towers on roofs, phone under the pillow.

India's story with tower limits is a small lesson in itself. India took the international (ICNIRP) limits in 2008, and then, on the advice of a committee set up in 2010, cut them to one-tenth for towers from September 2012, i.e. $$f/2000$$ W/m² between 400 and 2000 MHz and 1 W/m² above 2 GHz, along with a phone limit of 1.6 W/kg over 1 g.[^sar-india][^dot2022] TODO: the move back: the DoT's EMF portal now lists $$f/200$$ W/m² and 10 W/m² above 2 GHz, i.e. the full ICNIRP levels;[^tarang] cite the DoT order for the dates.

## What 30 years of data say

Physics says there is no mechanism. But biology has surprised physicists before, so the real test is to look at people: if phones caused brain cancer, the people who used them most should get more of it.

The biggest early study was Interphone: 2,708 people with glioma (the most common malignant brain tumour) and 2,409 with meningioma, from 13 countries, each compared with matched healthy people.[^interphone] Regular phone users, if anything, had a *lower* risk (an odds ratio of 0.81 for glioma, where 1 means no difference), which the authors put down to bias in who agreed to take part. After 10 years of use, the ratio was 0.98. Only the top 10% of users by recalled call time showed a raised ratio of 1.40, and in that group some people reported using the phone for more hours than is believable.[^interphone]

That is the problem with such 'case-control' studies: they ask people who already have a tumour to remember how much they used a phone ten years ago. A person with a brain tumour searches their memory much harder than a healthy person does. A better design is to start with healthy people, record how much they use the phone, and wait. Three large studies did this:

1. A Danish study followed all 358,403 people who had a mobile subscription before 1995 through 1990-2007. For 13 years or more of subscription, the risk ratio for brain and nerve tumours was 1.03 in men and 0.91 in women, and the tumours were not more common on the side of the head where people hold the phone.[^danish]
2. The UK Million Women Study followed 776,156 women for 14 years. Phone users had a brain tumour risk of 0.97 times that of women who had never used one, and daily use or 10 years of use made no difference.[^millionwomen]
3. COSMOS, in five European countries, recruited 264,574 people from 2007 to 2012 and checked their self-reported call time against the operators' records, which takes care of the memory problem. Each extra 100 hours of calls changed the glioma risk by a factor of 1.00. For more than 15 years of use, the factor was 0.97.[^cosmos]

In 2024 a review commissioned by the World Health Organization pooled 63 studies published between 1994 and 2022, from 22 countries.[^karipidis] For phone users against non-users, the pooled risk of glioma was 1.01; meningioma 0.92; acoustic neuroma (a tumour of the hearing nerve, right next to where the phone sits) 1.03; and brain tumours in children 1.06, with no rise for longer use or more calls. People living near broadcast towers or base stations had no higher risk of childhood leukaemia or brain tumours.[^karipidis]

There is a second test, one anybody can do: count tumours across a whole country. In the US, mobile subscriptions went from 2 per 100 people in 1990 to more than one per person by 2015.[^wb] If phones raised the risk of brain cancer even by half, with a lag of ten years, the national numbers would have climbed by now. They have not.

{% include phone-radiation/incidence.svg %}

*Figure 4. Top: new cancers of the brain and nervous system per 100,000 people a year in the US, 1980-2015, adjusted for age and for late reporting (SEER 9 registries).[^seer] Bottom: mobile subscriptions per 100 people in the US.[^wb]*

The US rate sat between 6.1 and 7.1 per 100,000 for the whole 35 years.[^seer] The same holds elsewhere. In Australia, 16,825 brain cancers in adults aged 20 to 59 from 1982 to 2013 show steady rates; the one rise, in glioblastoma during 1993-2002, came with MRI scanners spreading, and from 2003 to 2013, the years of heavy phone use, no tumour type went up, including glioma in the temporal lobe, the part of the brain closest to the ear.[^australia] The WHO review finds the same: the raised risks reported by a few case-control studies cannot be squared with the cancer rates actually seen in several countries over many years.[^karipidis]

TODO: sperm (myth 4), after the source.

## "But the WHO says it is possibly carcinogenic"

This is the line in every WhatsApp forward, and it is true. In 2011 the International Agency for Research on Cancer, a part of the WHO, put radio-frequency fields in its Group 2B, 'possibly carcinogenic to humans'.[^iarc] So, does that mean phones cause cancer? Absolutely NO.

TODO: what 2B means (hazard, not risk; limited evidence), what else sits in 2B, from the IARC list.

The other thing people quote is the 2018 study by the US National Toxicology Program, which exposed rats to 900 MHz phone signals for about 9 hours a day, from before birth to two years of age.[^ntp] Male rats got more tumours of the heart (malignant schwannoma): 5 or 6 out of 90 at the highest dose, against none out of 90 in the unexposed rats. But look at the doses: 1.5 to 6 W/kg over the *whole body*, while the public limit for the whole body is 0.08 W/kg,[^icnirp] i.e. 19 to 75 times more, and a phone only ever gives a few watts per kilogram to a few grams of the head. And there is a twist: the exposed male rats lived longer than the unexposed ones (25 of 90 unexposed males were alive at the end, against 45 to 60 of 90 exposed), because the unexposed ones died of kidney disease.[^ntp] Rats that die early have less time to grow tumours.

An Italian study at the Ramazzini Institute exposed 2,448 rats to a 1.8 GHz field for 19 hours a day for their whole lives and found more heart schwannomas only in males at the highest level, 50 V/m.[^ramazzini] The international guidelines looked at both studies and concluded that, between the problems in their statistics and dosimetry and the lack of consistency between them, they do not show that radio waves cause cancer.[^icnirp]

And no, 5G did not spread COVID. A virus travels in droplets; a radio wave carries no virus. TODO source.

## What is still open

Science does not hand out guarantees, and I will not pretend it does. The cohort studies have followed people for 10 to 15 years, not 40; children who grow up with a phone have been studied less than adults; and millimetre-wave 5G is too new for long-term data on people. But the open questions are about long-term use at levels we already know heat tissue by a fraction of a degree, not about any mechanism we know of, and every study that was set up to catch a large effect has come back empty.

## Back to Baba

TODO: final answer to Baba, a few plain lines. Until next time.

---

## References

[^nist]: NIST Chemistry WebBook, SRD 69, *Water*, gas phase ion energetics: ionisation energy 12.621 eV (evaluated). [link](https://webbook.nist.gov/cgi/cbook.cgi?ID=C7732185&Mask=20)

[^gabriel]: S. Gabriel, R. W. Lau and C. Gabriel, "The dielectric properties of biological tissues: III. Parametric models for the dielectric spectrum of tissues", *Physics in Medicine and Biology* 41, 2271-2293 (1996). [doi](https://doi.org/10.1088/0031-9155/41/11/003)

[^icnirp]: International Commission on Non-Ionizing Radiation Protection, "Guidelines for limiting exposure to electromagnetic fields (100 kHz to 300 GHz)", *Health Physics* 118(5), 483-524 (2020), Tables 2, 5 and 6 and Appendix B. [link](https://www.icnirp.org/cms/upload/publications/ICNIRPrfgdl2020.pdf)

[^sar-india]: Telecommunication Engineering Centre (DoT), *White Paper on Human Exposure Requirement for EMF Exposure in view of ICNIRP 2020 Regulation* (2023), section 3 and Table 1. [link](https://tec.gov.in/pdf/Studypaper/White%20Paper%20on%20Human%20Exposure%20Requirement%20for%20EMF%20Exposure%20in%20view%20of%20ICNIRP%202020%20Regulation.pdf)

[^dot2022]: Department of Telecommunications, *Study Paper on Monitoring of EMF Radiation from Mobile Towers* (July 2022), p. 1. [link](https://www.dot.gov.in/static/uploads/2025/08/c0e017ff1f7d077ba2de434d1929dcb4.pdf)

[^tarang]: Department of Telecommunications, Tarang Sanchar EMF portal, "EMF Norms - Mobile Tower Antennas", accessed 6 December 2026. [link](https://tarangsanchar.gov.in/EMFPortal/DoT/EMFRadiationNorms)

[^interphone]: The INTERPHONE Study Group, "Brain tumour risk in relation to mobile telephone use: results of the INTERPHONE international case-control study", *International Journal of Epidemiology* 39(3), 675-694 (2010). [doi](https://doi.org/10.1093/ije/dyq079)

[^danish]: P. Frei et al., "Use of mobile phones and risk of brain tumours: update of Danish cohort study", *BMJ* 343, d6387 (2011). [doi](https://doi.org/10.1136/bmj.d6387)

[^millionwomen]: J. Schüz et al., "Cellular telephone use and the risk of brain tumors: update of the UK Million Women Study", *Journal of the National Cancer Institute* 114(5), 704-711 (2022). [doi](https://doi.org/10.1093/jnci/djac042)

[^cosmos]: M. Feychting et al., "Mobile phone use and brain tumour risk: COSMOS, a prospective cohort study", *Environment International* 185, 108552 (2024). [doi](https://doi.org/10.1016/j.envint.2024.108552)

[^karipidis]: K. Karipidis et al., "The effect of exposure to radiofrequency fields on cancer risk in the general and working population: a systematic review of human observational studies, Part I", *Environment International* 191, 108983 (2024). [doi](https://doi.org/10.1016/j.envint.2024.108983)

[^australia]: K. Karipidis et al., "Mobile phone use and incidence of brain tumour histological types, grading or anatomical location: a population-based ecological study", *BMJ Open* 8, e024489 (2018). [doi](https://doi.org/10.1136/bmjopen-2018-024489)

[^iarc]: R. Baan et al., "Carcinogenicity of radiofrequency electromagnetic fields", *The Lancet Oncology* 12(7), 624-626 (2011). [doi](https://doi.org/10.1016/S1470-2045(11)70147-4)

[^ntp]: National Toxicology Program, *Technical Report 595: Toxicology and carcinogenesis studies in Hsd:Sprague Dawley SD rats exposed to whole-body radio frequency radiation at a frequency (900 MHz) and modulations (GSM and CDMA) used by cell phones* (2018). [link](https://ntp.niehs.nih.gov/go/tr595abs)

[^seer]: N. Howlader et al. (eds), *SEER Cancer Statistics Review, 1975-2015*, National Cancer Institute, section 3 (brain and other nervous system), Table 3.4. [link](https://seer.cancer.gov/csr/1975_2015/results_merged/sect_03_brain_ons.pdf)

[^wb]: World Bank, World Development Indicators, "Mobile cellular subscriptions (per 100 people)" (IT.CEL.SETS.P2), from ITU data, CC BY 4.0. [link](https://data.worldbank.org/indicator/IT.CEL.SETS.P2)

[^ramazzini]: L. Falcioni et al., "Report of final results regarding brain and heart tumors in Sprague-Dawley rats exposed from prenatal life until natural death to mobile phone radiofrequency field representative of a 1.8 GHz GSM base station environmental emission", *Environmental Research* 165, 496-503 (2018). [doi](https://doi.org/10.1016/j.envres.2018.01.037)
