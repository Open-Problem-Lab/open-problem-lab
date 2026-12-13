# Dataset Inventory

Reviewed 2026-12-13. The records in `evidence.json` identify the editions and the tables or metadata fields to reproduce these classifications.

| Source                                                     | Grain and reference period                                | Use                                                          | Limit                                                                                                     |
| ---------------------------------------------------------- | --------------------------------------------------------- | ------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------- |
| Ghana DHS, table 2.12                                      | Household survey, 16 regions, 2022–23                     | Secondary attendance by sex, ages 13–18                      | A child absent from secondary education may never have entered it.                                        |
| Ghana MICS, tables LN.2.4 and LN.2.6                       | Weighted household survey, 10 survey-era regions, 2017–18 | Adjusted attendance separately for lower and upper secondary | Attendance at a higher level counts. Harmonize levels and regional boundaries before comparing with DHS.  |
| UIS via World Development Indicators, SE.SEC.CMPT.LO.FE.ZS | Country/year; February 2026 release                       | National context for entry into the last grade               | The numerator includes entrants of any age and does not count graduates.                                  |
| Giga / South African EMIS                                  | School location, 2025 school register                     | Candidate destinations after filtering for secondary level   | Coordinates alone do not measure walking time, safety, capacity or attendance.                            |
| Ghana MICS child marriage snapshot                         | Women aged 20–24, 2017–18 survey regions                  | Prevalence of first marriage or union before 18              | Same survey as the attendance tables; neither independent corroboration nor individual dropout histories. |

## Access and rejection rule

The survey reports and indicator metadata can be checked without household records. The Ghana MICS report describes research-use conditions in section 2.9. Public report access does not confer redistribution rights over DHS or MICS microdata. Verify the licence of the specific school export before distributing features; no coordinates or individual records are reproduced here.

Reject district rankings inferred from regional estimates. Before comparing two surveys, a reviewer should reconcile their age ranges, level definitions, sample weights and boundaries and check design-based uncertainty for the proposed comparison.
