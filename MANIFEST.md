# Prior-Art Commit Manifest

A signed record of commit hashes for prior-invention work by Andrew Sanders,
published to establish public, independently-verifiable prior-art dates.

Each SHA commits to the exact tree content plus metadata (git SHA-1 over the
whole tree, parent hashes, and commit message). Publishing the SHA here, on a
date, proves the referenced content existed at-or-before that date. The source
itself lives in private repositories; the SHA can be verified against them if
access is ever granted.

## How to verify

```
git clone <private-repo-url>
git show <sha>
```

The `git show` tree hash must match the SHA listed here. A GitHub push receipt
for *this* manifest repo independently timestamps when these hashes were made
public.

## edgenucleo (EdgeTX firmware port) — private repo `ars1979/edgenucleo`

Branch `lh-pc4-lv-pc5`.

STM32H750 port (2026-12-12):
- ce7dfa71387ddad06d9f4ac8cf11cbc878a3d111  Nucleo H750ZI: compile fixes + internal-flash linker
- 1b4210d70873dd4cef5405779a4856053cab27ad  datastructs: add NUCLEO_H750 to the 128x64 CHKSIZE branch
- 2f055f01389634d4959f4d28b1ead5e175f60b29  storage/yaml: register NUCLEO_H750 (128x64 datastructs)
- afaca0e9c8c5b816f0f3e8fd9cb02b65a15a3342  Nucleo H750ZI: port nucleo_f439 bench target to STM32H750

STM32F439ZI bench port (2026-06-24 → 2026-08-05):
- d72acbf41d8ed4f476ee6e81600d32a054763581  Nucleo F439ZI: move LH/LV to PC4(ADC1_IN14)/PC5(ADC1_IN15) on CN12 — PB0 has no ADC function
- fafcf05b7f13333ed5fc486297caa201b4a0aec7  Nucleo F439ZI: enable rotary encoder on PD12/PD13 (CN10 D29/D28)
- 472a5efa40c65dc4ce7fe5abff10bd15b72e57bd  Nucleo F439ZI: move LV from PA1(ADC1_IN1) to PC0(ADC1_IN10) — fixes noise on PA1
- c3570ef9e99afc7a5c18f56566e0d69d39df32dc  Nucleo F439ZI: clean rewrite — EMA 7/8, invert only output, keep _flt state correct
- 7eaa73788ffc8996baefcdd3023f196481b20e9e  Nucleo F439ZI: fix EMA state corruption — keep _flt in normal polarity, invert only output
- 8d35fa534d15ed4be7022e9299a47aa0b85cbf20  Nucleo F439ZI: fix inversion ordering — invert before writing calibrated values
- 05e2ff2fdbe2ed96ad52785fce4abe3c1e145792  Nucleo F439ZI: remove LV inversion, restore missing getAnalogValues() line
- 5bb7e5bc12ec08c31f1f07f29660d33e626a3d96  Nucleo F439ZI: ADC EMA 15/16 — heavier filtering for noisy LV on PA1
- 8a87ebbf95bbf4bcc97a0c8800b10504bf9259fb  Nucleo F439ZI: ADC EMA 7/8 — middle ground between noise and lag
- ac2073c76e8d57a5b7c4129ee83b5c248cb793e4  Nucleo F439ZI: fix LV backwards + half range — lighter EMA 3/4, invert ch1
- 73ae67bf16e63c15f37b717f3e9d00c90705036d  Nucleo F439ZI: ADC working with bench debug, reads 0 on all pins - check Jumper JP6/JP7
- 2697b5aa10dc7018ad875b9ed2f5cb8b6ad76ea9  Nucleo F439ZI: ADC driver with prescaler attempt
- 8f6e89d40332fa00ef4298522fa35921fa66226b  Nucleo F439ZI: working minimal ADC driver + button fix in ADC init
- a9ccb71874058e77dddf732d5b6dcbe86648d76f  Nucleo F439ZI: DMA ADC driver with fixed pin array
- 91c5c91739126446631e520ecde8bd8a29ef8ac2  WIP: ADC driver (working after reset, stuck in wait_completion)
- 0ff2c4cb81be2a454997af662e2c95acf73a636d  Nucleo F439ZI: polling ADC driver (PA0-PA3, ADC1)
- 57c3baec27979bd1ae018a1810647111dd56cb6d  Nucleo F439ZI: fix ADC driver pin array format
- e0f35c0ad27f3df510fc0c4f452d495df20c0779  Nucleo F439ZI: real ADC driver (PA0-PA3, ADC1, DMA2 Stream4)
- 321686310894605e471618e2772ff1b8a2a99c7b  Nucleo F439ZI: remap keys to CN10 D2-D5 (PF15/PE13/PF14/PE11)
- 4dbaee5b15346ae097e3049c2a3facb55a6ef810  Nucleo F439ZI: USB mode bypass, bootloader USB fix
- b1b058499511041f3c7bb49594d87f4d510fa860  Nucleo F439ZI: LCD init fix, EEPROM I2C_B1 defines, warning bypasses

## edgetx-pcbs (PCB designs) — private repo `ars1979/edgetx-pcbs`

- dd865ec03bf3779a392aa3b3d8bf2b1b0d628f18  EdgeTX PCB designs: X7 v1.1/v1.2, F439 shields, pill-reader (2026-12-13)
