# MAIA detector models - Overview

The following MAIA detector models are available in k4geo ( current production models **MAIA_v0** )

| Model         |  Description               | Hcal   |  Ecal   | Muon     | Status            |
| ------------- | ---------------------------|--------|---------|----------|-------------------|
| MAIA_v0	    | Initial MAIA design        | sci    | Si      | RPC      |  validated        |
| MAIA_v1	    | MAIA_v0 geometry, computed field map | sci    | Si      | RPC      |  development      |
| MAIA_v0_SCEPCal | MAIA_v0 with the SCEPCal crystal ECal | sci | PbWO crystals (dual readout) | RPC | development |
| ------------- | ---------------------------|--------|---------|----------|-------------------|

## Details

### MAIA_v0
- Initial detector model
- Used for ESPPU 2026 update and 2502.00181
- Compact file: [./MAIA_v0/MAIA_v0.xml](./MAIA_v0/MAIA_v0.xml)
- Solenoid field: [Field_Solenoid_Analytic_5T.xml](./MAIA_v0/Field_Solenoid_Analytic_5T.xml) —
  DD4hep's idealised `solenoid`, a uniform 5 T inside the coil and a uniform
  -0.937 T in the return annulus, with no Br and a hard cut at `zmax`

### MAIA_v1
- Same geometry as MAIA_v0, included directly from `../MAIA_v0/`, so the two
  cannot diverge in geometry; only the field description differs
- Compact file: [./MAIA_v1/MAIA_v1.xml](./MAIA_v1/MAIA_v1.xml)
- Solenoid field: [Field_Solenoid_Map_5T.xml](./MAIA_v1/Field_Solenoid_Map_5T.xml) —
  a computed (Br, Bz) map with a realistic fringe field and a non-zero radial
  component, so track states in the calorimeter endcaps no longer sit on a
  5 T to 0 T cliff
- The map is `fieldmaps/MAIA_fieldMap_Solenoid5T_v1.root`, regenerated with
  [utils/make_maia_fieldmap.py](../../../utils/make_maia_fieldmap.py). Its
  methodology, ROOT file format and validation are documented in
  [./MAIA_v1/fieldmap_description.md](./MAIA_v1/fieldmap_description.md)

### MAIA_v0_SCEPCal
- MAIA_v0 with the W/Si ECal replaced by the SCEPCal segmented crystal dual-readout calorimeter
  (the `SCEPCal_MainLayer` detector also used in IDEA_o2_v01; main layer only, no timing layer)
- Compact file: [./MAIA_v0_SCEPCal/MAIA_v0_SCEPCal.xml](./MAIA_v0_SCEPCal/MAIA_v0_SCEPCal.xml); every other
  sub-detector and the field are included unchanged from `../MAIA_v0/`
- SCEPCal parameters: [./MAIA_v0_SCEPCal/SCEPCal_MAIA_v0.xml](./MAIA_v0_SCEPCal/SCEPCal_MAIA_v0.xml)
  - barrel inner radius 1875 mm, half length 2311 mm (the endcap envelope then starts at |z| = 2307.3 mm, clear
    of the trackers at 2306 mm); 128 phi slices, 1 cm crystal towers
  - 5 cm front + 18 cm rear PbWO crystals (~26 X0), so that the calorimeter fits inside the MAIA HCal
    (barrel r <= ~2116 mm, endcap |z| <= ~2546 mm); the conical tips of the barrel envelope are clipped
    at `HCalEndcap_min_z` with the `envelopeMaxZ` option
  - built as two subdetectors from the same `SCEPCal_MainLayer` factory (`construct="false"` on the other part),
    so both are top-level DetElements registered with the VolumeManager and carry their own type flags and
    `LayeredCalorimeterData`: `SCEPCal_Barrel` (ID and `system` = `DetID_ECal_Barrel`, 20) and `SCEPCal_Endcap`
    (`DetID_ECal_Endcap`, 29; both endcaps in one assembly, with child DetElements `SCEPCal_Endcap_positive`
    and `SCEPCal_Endcap_negative`, told apart by the theta index)
  - readouts `SCEPCal_MainBarrel` and `SCEPCal_MainEndcap`; `SCEPCal_MainSDAction` names its collections after
    the readout: `SCEPCal_MainBarrelEdep`, `SCEPCal_MainBarrelScounts`, `SCEPCal_MainBarrelCcounts` and the same
    for `SCEPCal_MainEndcap`. Cherenkov photons are produced by Geant4, so the
    simulation needs Cherenkov/optical-photon physics; scintillation is parametrized from the energy deposit
- `Solenoid_half_length` reduced from 2307 mm to 2292 mm so the solenoid clears the SCEPCal endcap front face.
  The field is unchanged (its `zmax` is set from `ECalEndcap_min_z`, which is kept)
- The gaps between the round SCEPCal and the 12-sided HCal are left as world material
- The digitisation/reconstruction (MAIAConfig) still expects the MAIA_v0 ECal collections and is not
  adapted to this model
