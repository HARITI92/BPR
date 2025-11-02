# This is Git's per-user configuration file.
[user]
# Please adapt and uncomment the following lines:
	name = Mehdi Hariti
	email = med.mehdi.h@gmail.com

[core]
	longpaths = true
	editor = 'C:/Program Files/Notepad++/notepad++.exe' -multiInst -nossession
[init]
	defaultbranch = main
# Preparation of sgRNA expression vectors
## 1. Ligation cloning
- Preparation of sgRNA oligos : Design and order complementary oligonucleotides encoding the desired sgRNA sequence. Resuspend oligos in nuclease-free water to a concentration of 100 μM.
Oligo annealing: Mix 1 μL each of forward and reverse sgRNA oligos (100 μM), 1 μL of 10× T4 ligase buffer, and 7 μL of water. Heat to 95 °C for 5 min and allow to cool slowly to RT (~30 min) to anneal the oligos.
- Vector preparation: Digest 2 μg of sgRNA plasmid (with dual BbsI sites) using BbsI at 37 °C for 1 h. Purify the digested vector using a gel extraction cleanup kit.
- Ligation reaction: Combine 50 ng of BbsI-digested plasmid, annealed oligos (3:1 molar ratio), 1 μL of 10× T4 ligase buffer, 1 μL of T4 DNA ligase, and water to 10 μL. Incubate at 16 °C overnight.
## 2. Heat shock transformation of bacteria
- Add 10 ng of ligation reaction to competent E. coli TOP10 cells (50 μL) that have just begun to thaw and mix by tapping gently. Incubate the tubes with cells on ice (4 °C) for 30 min. Transfer the tubes to 42 °C for 45 s. Pour 900 μL of prewarmed LB medium on the cells and incubate for 1 h at 37 °C in a shaking incubator (250 rpm). 
- Centrifuge the tubes for 3 min at 0,8× g (RT). Discard half of the supernatant (SN). Resuspend the cells in the rest of the SN and sow on a prepared solid medium with kanamycin as a selection antibiotic. Incubate the plates at 37 °C overnight. Store plates with bacteria at 4 °C for 1–2 weeks.
## 3. Plasmid isolation
- Transfer a single bacterial colony from a solid substrate to a liquid LB medium with a selective antibiotic and incubate overnight (12–16 h) at 37 °C on a shaker. Centrifuge the overnight culture at 7,000× g for 15 min at 4 °C. Resuspend the bacterial pellets in 4 mL of buffer P1. Add 4 mL of P2 lysis buffer to the cell suspensions. Mix by gently inverting the 50 mL tube until the lysate becomes viscous. Incubate the lysates for 3 min at RT. Add 4 mL of P3 neutralization buffer to the lysate and mix immediately by vigorously inverting the tube 4–6 times. 
- Transfer the lysate to the QIAfilter and incubate for 10 min at RT. Filter the lysate through the QIAfilter, add 2 mL of BB buffer to the filtrate, and mix by inverting 4–6 times. Transfer the lysate to QIAGEN Plasmid Plus Midi spin columns and apply a vacuum of ~300 mbar until all the liquid has passed through the column. Wash the column 2× with 700 μL of ETR buffer each time using a vacuum. Centrifuge the columns at 10,000× g for 1 min to eliminate residual wash buffer. 
- Transfer the columns to 1.5 mL tubes. Add 200 μL of EB buffer and incubate for ≥1 min at room temperature. Centrifuge at 10,000× g for 1 min to obtain dissolved plasmid DNA in the eluate.
** # Cultivation and propagation of αTC1-6 cells**
**## 1. Incubate a mouse pancreatic αTC1 clone 6 cell line at 37 °C in humidified air containing 5% CO2 in α final medium, which contains 15.25 mM glucose. Change the medium every second day, without PBS washing. When cells reach 85% confluency (T-25 flask), transfer half of the cells to a new T-25 flask for further cell propagation:**
**- Wash the cells with 5 mL of PBS.**
**- Add 1 mL of cell dissociation buffer and gently rock the flask to immerse the cells at RT for 2 min.**
**- Leave the flask for an additional 3 min at RT in the laminar flow hood.**
**- Detach the cells with 4 mL of α final medium and transfer the cell suspension to the 10 mL centrifuge tube.**
**- Centrifuge the tube with the cell suspension at 120× g for 5 min. Remove medium and resuspend the cell pellet in fresh α final medium.**
**- Add half an aliquot of cell suspension to a new T-25 flask.**
**- Incubate cells at 37 °C.**

