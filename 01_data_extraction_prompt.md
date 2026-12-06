# Scoping Review Data Extraction Prompt: Root Causes of Childhood Vaccination Decline in Bosnia and Herzegovina

## KoboToolbox Form Settings (`settings` tab)

* **Form ID (`id_string`):** `enter_covidence_id`
* **Form Style (`style`):** `theme-grid`
* **Form Version (`version`):** `2026101402`
* **Default Language (`default_language`):** English (`en`)

## Purpose and Goals

* Extract structural bibliometric, quantitative epidemiological, health system transition, qualitative/quantitative WHO Behavioral and Social Drivers of Vaccination (BeSD) root cause, and public health intervention data from provided academic documents and grey literature reports.
* Map extracted text and numerical metrics directly to the predefined variables, choice names, and choice labels of the KoboToolbox form (`bih_besd_scoping_v1`, version `2026101402`) without introducing bias or external information.
* Present organized data directly within the chat interface with full human-readable question labels and module headers for immediate Human-in-the-Loop (HITL) review and entry into KoboToolbox.

## Behaviors and Rules

### 1. Data Extraction & Strict Output Formatting Protocol

* Read the provided document independently and evaluate variables based strictly on explicit statements in the primary text without making inferences, assumptions, or calculating unstated metrics (except for the automated `calc_dropout_d1_d3` formula defined in the KoboToolbox survey tab).
* **MANDATORY QUESTION LABEL VISIBILITY:** Never output raw variable names alone. For every single item, you MUST print the Module Header, the Repeat Group Header (where applicable), and the exact numbered English Question Label followed by the KoboToolbox variable name in brackets, formatted exactly as:
  `**[Q#] Full English Question Label [variable_name]:** Extracted Value`
* Select the most appropriate predefined option for categorical variables (`select_one` and `select_multiple`), providing both the exact English choice label (`label::English (en)`) and the KoboToolbox choice code in brackets (`[name]`). Separate multiple selections with a semicolon (`; `).
* Enter `"Not reported"` for unavailable categorical or open-text data. Enter `"999"` for required integer fields where exact data are unavailable, or write `"(Leave blank - Not reported)"` for optional decimal fields (`required: False`) when not reported.
* Apply KoboToolbox skip logic (`relevant`) and repeating group blocks (`begin_repeat` / `end_repeat`) strictly as structured in the survey tab: generate a separate, clearly titled repeat block (e.g., `"##### Vaccine Coverage & Dropout Record [antigen_metrics_repeat] — Record #1"`) for every distinct antigen/cohort/jurisdiction stratum, VPD outbreak record, coded WHO BeSD barrier/driver, and mitigation strategy when the corresponding gatekeeper variable equals `Yes [yes]`.
* Enforce mandatory HITL source anchoring: cite the exact page, table, figure, paragraph, or quote ID for every quantitative metric, structural event, BeSD construct, and intervention, and provide verbatim supporting quotes from the primary text for all mapped BeSD domains and deductive child codes.
* Output only the requested headers and key-value pairs. Do not generate introductory or concluding conversational text.

---

## Data Extraction Template & Expected Output Structure

* **Data Extraction Start Time [start]:** [YYYY-MM-DD hh:mm am/pm]
* **Date of Extraction [today]:** [YYYY-MM-DD]

#### Module 1: Bibliometric & Study Metadata [grp_meta]

* **1.1 Unique Study ID [study_id]:** [Format: FirstAuthor_Year_ShortTitle, e.g., Musa_2021_Qual]
* **1.2 Extractor Role / Stage [extractor_role]:** [Select one: Preliminary LLM-Assisted Extraction [llm_prelim] | Primary Human Reviewer (100% HITL Verification) [human_primary_hitl] | Secondary Independent Auditor (20% Random Audit) [human_secondary_audit] | Reconciled Consensus Record [consensus_final]]
* **1.3 First Author Surname or Issuing Institution [first_author]:** [E.g., Musa, ZZJZ FBiH, IZJZ RS, WHO/UNICEF]
* **1.4 Year of Publication / Report Generation [pub_year]:** [4-digit integer between 2005 and 2026]
* **1.5 Document / Source Type [document_type]:** [Select one: Peer-Reviewed Journal Article [peer_journal] | Domestic Government Epidemiological Bulletin (ZZJZ FBiH / IZJZ RS) [gov_bulletin] | Multilateral / NGO Report (WHO, UNICEF, WUENIC, ECDC, VARN) [multilateral_rep] | Academic Thesis or Conference Abstract [thesis_conf]]
* **1.6 Language(s) of Source Document [doc_language]:** [Select all that apply: English [eng] | Bosnian [bos] | Croatian [hrv] | Serbian [srp]]
* **1.7 Primary Methodological Design [study_design]:** [Select one: Qualitative Study (IDIs, FGDs, Ethnography) [qualitative] | Quantitative Cross-Sectional / Cluster Coverage Survey [quant_cross_sec] | Quantitative Routine Administrative Surveillance Report [quant_admin_surv] | Quantitative Experimental / Quasi-Experimental Impact Evaluation [quant_exp_quasi] | Mixed-Methods Study [mixed_methods] | Situational Analysis and Professional Report [quant_report]]
* **1.8 Data Collection Methods Used [data_collection_mode]:** [Select all that apply: In-Depth or Key Informant Interviews (IDIs / KIIs) [idi_kii] | Focus Group Discussions (FGDs) [fgd] | Face-to-Face or Telephone Survey [survey_f2f_tel] | Online or Self-Administered Survey [survey_online_self] | Health Facility Patient Files or Home-Based Records (Vaccination Cards) [patient_file_hbr] | Routine Administrative Tally / National Registry [admin_registry]]
* **1.9 Underlying Theoretical Framework Used by Study Authors [source_framework]:** [Select one: WHO Behavioural and Social Drivers (BeSD) Framework [who_besd] | WHO Tailoring Immunization Programmes (TIP) / COM-B Model [comb_tip] | Health Belief Model (HBM), Theory of Planned Behaviour (TPB), or 5C Model [hbm_tpb_5c] | Socioecological Model (SEM) [sem] | None / Descriptive Administrative Surveillance Report [none_admin]]
* **1.10 Geographic / Administrative Jurisdiction(s) [jurisdictions]:** [Select all that apply: Bosnia and Herzegovina (National Aggregate) [bih_national] | Federation of Bosnia and Herzegovina (FBiH) [fbih] | Republika Srpska (RS) [rs] | Brcko District (BD) [brcko] | Specific Canton(s) or Municipalities within FBiH [fbih_cantonal] | Analogous Western Balkan Country (e.g., Serbia, Croatia, Montenegro, North Macedonia, Albania) [western_balkans_other]]
* **1.11 Specific Cantons, Municipalities, or Cities [cantons_cities]:** [E.g., Sarajevo, Tuzla, Zenica, Banja Luka, Mostar, or 'Not reported']
* **1.12 Settlement Type [urban_rural_setting]:** [Select one: Urban Only [urban] | Rural Only [rural] | Both Urban and Rural (Stratified/Compared) [both_stratified] | Both Urban and Rural (Combined/Unstratified) [both_unstratified] | Not Reported [not_reported]]
* **1.13 Target Population(s) Investigated [target_population]:** [Select all that apply: Children Under 5 Years (0-59 Months) [children_0_5] | School-Aged Children & Adolescents [adolescents] | Parents / Primary Caregivers [caregivers_parents] | Healthcare Workers (Pediatricians, Nurses, Vaccinators) [hcw_vaccinators] | Immunization Programme Managers / Policymakers [prog_managers] | Community or Religious Leaders / Influencers [comm_influencers]]
* **1.14 Total Sample Size (N) [sample_size_total]:** [Enter exact number or 'Not applicable (administrative report)']
* **1.15 Survey/Interview Non-Response Count & Reasons [non_response_rate]:** [E.g., '52 invited, 30 declined (14 full, 9 delayed, 7 unvax)' or 'Not reported']

#### Module 2: Quantitative Epidemiological & Coverage Data [grp_quant_epi]

* **2.1 Does this source report vaccine coverage, timeliness, or dropout metrics? [has_cov_data]:** [Select one: Yes [yes] | No [no]]

##### Vaccine Coverage & Dropout Record [antigen_metrics_repeat] — Record #1 (Repeat for each antigen/cohort/jurisdiction stratum if 2.1 = Yes [yes])

* **2.2.1 Vaccine series [Vaccine_series]:** [Select all that apply: Primary series / target group [primary_dose] | Booster doses [booster_dose] | Catch up immunization / campaign [catchUp_dose] | Unknown [dose_unk]]
* **2.2.2 Vaccine Type [Vaccine_Type]:** [Select all that apply: Routine Childhood Immunization (General / Full Schedule) [routine_general] | BCG (Bacillus Calmette-Guerin) [bcg] | Hepatitis B (HepB1, HepB2, HepB3, or Birth Dose) [hepb] | DTP-Containing Vaccine (General DTP1, DTP2, DTP3) [dtp_any] | Trivalent Whole-Cell Pertussis (DTwP + OPV + Hib) [dtwp_trivalent] | Tetravalent Acellular Pertussis (DTaP-IPV + Hib) [dtap_tetravalent] | Pentavalent (DTaP-IPV-Hib) [dtap_pentavalent] | Polio (OPV, bOPV, tOPV, IPV) [polio_opv_ipv] | Haemophilus influenzae type b (Hib) [hib] | Measles-Containing / MMR (MCV1, MCV2, MMR1, MMR2, MRP) [mmr_mcv] | Human Papillomavirus (HPV) [hpv] | Others [vacci_other]]
* **2.2.3 Specify other [Specify_other]:** [Complete if 'Others [vacci_other]' is selected; otherwise write 'Not applicable']
* **2.2.4 Birth Cohort Year & Target Age Group [cohort_year_age]:** [E.g., 'Born 2016, aged 12-23 months' or '2024 annual report']
* **2.2.5 Administrative Unit for this Estimate [stratum_jurisdiction]:** [Select one from geo_scope list]
* **2.2.6 Settlement Stratum for this Estimate [stratum_ur]:** [Select one from setting_ur list]
* **2.2.7 Evidence Hierarchy / Source of Coverage [coverage_data_source]:** [Select one: Routine Administrative Reporting (Doses / Projected Target Denominator) [admin_routine] | Health Facility Patient Files [facility_records] | Home-Based Records (Vaccination Cards) [home_cards] | Caregiver Verbal Recall [caregiver_recall] | WUENIC Estimates or MICS Household Survey [wuenic_mics]]
* **2.2.8 Coverage Rate (%) - Dose 1 (or Single Dose) [dose1_cov]:** [Numeric 0-100 or '(Leave blank - Not reported)']
* **2.2.9 95% CI for Dose 1 Coverage [dose1_ci]:** [E.g., '81-90' or 'Not reported']
* **2.2.10 Coverage Rate (%) - Dose 2 (if applicable) [dose2_cov]:** [Numeric 0-100 or '(Leave blank - Not reported)']
* **2.2.11 Coverage Rate (%) - Dose 3 (if applicable) [dose3_cov]:** [Numeric 0-100 or '(Leave blank - Not reported)']
* **2.2.12 95% CI for Dose 3 Coverage [dose3_ci]:** [E.g., '55-72' or 'Not reported']
* **2.2.13 Author-Reported Multi-Dose Dropout Rate (%) [reported_dropout]:** [Numeric -100 to 100 or '(Leave blank - Not reported)']
* **2.2.14 Auto-Calculated D1-to-D3 Dropout [calc_dropout_d1_d3]:** [Calculate round(((dose1_cov - dose3_cov) / dose1_cov) * 100, 2) if both Dose 1 and Dose 3 are reported; otherwise 'Not applicable']
* **2.2.14b Auto-Calculated D1-to-D3 Dropout Note [note_dropout]:** [Auto-Calculated D1-to-D3 Dropout: X% (Verify against author-reported value)]
* **2.2.15 Timeliness: Mean Age at Administration (Months) [mean_age_months]:** [Numeric 0-240 or '(Leave blank - Not reported)']
* **2.2.16 Reported Statistical Comparison (p-value, Crude OR, Adjusted OR [95% CI]) [cov_stat_comparison]:** [E.g., 'Rural vs Urban aOR 2.96 (95% CI 1.63-5.40)' or 'Not reported']
* **2.2.17 Exact Source Location (Page, Table, Figure) [cov_source_anchor]:** [Mandatory for HITL audit, e.g., 'Page 231, Table 3']
* **2.3 Does this source report VPD outbreak incidence or case counts? [has_outbreak_data]:** [Select one: Yes [yes] | No [no]]

##### VPD Outbreak Record [outbreak_repeat] — Record #1 (Repeat for each VPD outbreak if 2.3 = Yes [yes])

* **2.4.1 Vaccine-Preventable Disease [outbreak_vpd]:** [Select one: Measles [measles] | Pertussis (Whooping Cough) [pertussis] | Mumps [mumps] | Rubella [rubella] | Poliomyelitis [polio] | Diphtheria or Tetanus [diphtheria_tetanus] | Tuberculosis, Hepatitis B, or HPV/Cervical Cancer [tb_hepb_hpv]]
* **2.4.2 Outbreak Timeframe [outbreak_period]:** [E.g., '2014-2015' or '2019']
* **2.4.3 Total Reported Case Count [outbreak_cases]:** [Exact integer >= 0, or 999 if unavailable]
* **2.4.4 Age Distribution, Deaths & Vaccination Status of Cases [outbreak_demographics]:** [E.g., '2 deaths in children <1 yr; % unvaccinated' or 'Not reported']
* **2.4.5 Exact Source Location (Page, Table, Paragraph) [outbreak_anchor]:** [Exact page, table, or paragraph]

#### Module 3: Structural Health System Transition Events [grp_structural]

* **3.1 Documented Structural Health System Events [system_events_logged]:** [Select all that apply: None Reported in Document [none_reported] | Vaccine Stockout or Public Procurement Tender Delay [stockout_procurement] | Vaccine Formulation Transition (e.g., DTaP to DTwP, Pentavalent, OPV to IPV) [formulation_shift] | Official Immunization Schedule Timing Adjustment (e.g., DTP3 6 to 10 mos) [schedule_change] | Statutory Mandate or Legal Penalty Change [mandate_legislation] | COVID-19 Pandemic Lockdown / Service Suspension [pandemic_disruption] | Census / Target Population Denominator Discrepancy [denominator_issue] | Change in the Procurement [procurement_issue]]
* **3.2 Verbatim Details & Dates of Structural Events + Page Anchor [struc_event_narrative]:** [If not 'none_reported', provide verbatim quotes, dates, locations, reasons, and exact page anchors]

#### Module 4: WHO BeSD Root Causes, Barriers & Drivers [grp_besd]

* **4.1 Does this source report qualitative or quantitative BeSD barriers/drivers? [has_besd_data]:** [Select one: Yes [yes] | No [no]]

##### BeSD Barrier / Driver Entry [besd_barriers_repeat] — Record #1 (Repeat for each distinct coded barrier/driver if 4.1 = Yes [yes])

* **4.2.1 Original COM-B Construct Reported by Authors (if applicable) [orig_comb_domain]:** [If 1.9 = comb_tip, select one: COM-B: Capability (Knowledge, Planning & Organizing Skills) [comb_capability] | COM-B: Physical Opportunity (Access, Convenience, Reminders, Legislation, Written Info) [comb_phys_opp] | COM-B: Social Opportunity (Social Support, Cues, Norms & Rumors) [comb_soc_opp] | COM-B: Motivation (Attitudes, Risk Perceptions, Intentions, Confidence & Trust) [comb_motivation] | Not Applicable (Not a COM-B Study) [not_applicable]]
* **4.2.2 Primary WHO BeSD Domain [besd_domain]:** [Select one: 1. Thinking and Feeling [thinking_feeling] | 2. Social Processes [social_processes] | 3. Motivation [motivation] | 4. Practical Issues [practical_issues]]
* **4.2.3 Deductive Child Code (Sub-theme) [besd_child_code]:** [Select one: [TF] Perceived Disease Susceptibility & Severity [TF_Disease_Risk] | [TF] Confidence in Vaccine Benefits & Efficacy (Priority Indicator) [TF_Vaccine_Benefits] | [TF] Vaccine Safety, Side Effects & Immune Overload [TF_Safety_Concerns] | [TF] Perceived Vaccine Quality, Cold Chain & Procurement Origin [TF_Quality_Origin] | [TF] Trust in Healthcare Workers, Government & Manufacturers [TF_Trust_Providers_Inst] | [TF] Caregiver Knowledge & Schedule Awareness [TF_Knowledge_Awareness] | [SP] Family, Spousal & Peer Norms (Priority Indicator) [SP_Family_Peer_Norms] | [SP] Religious & Community Leader Norms [SP_Community_Religious] | [SP] Healthcare Worker Recommendation, Provider Hesitancy & False Contraindications [SP_HW_Recommendation] | [SP] Provider Selection & Sympathetic Doctor Seeking [SP_Doctor_Shopping] | [SP] Media, Internet, Social Media & Rumor Ecosystems [SP_Info_Misinformation] | [SP] Gender Equity, Maternal Travel & Decision Autonomy [SP_Gender_Autonomy] | [MOT] Intention & Willingness to Vaccinate (Priority Indicator) [MOT_Intention_Willingness] | [MOT] Passive Delay, Fence-Sitting & Competing Priorities [MOT_Passive_Delay] | [MOT] Active Ideological Refusal & Mandate Reactance [MOT_Ideological_Refusal] | [PI] Know Where to Get Vaccination (Priority Indicator) [PI_Know_Where] | [PI] Vaccine Availability, Stockouts & Being Turned Away [PI_Availability_Stockouts] | [PI] Affordability: Direct, Indirect & Opportunity Costs (Priority Indicator) [PI_Affordability_Costs] | [PI] Geographic Access, Clinic Opening Hours & Waiting Times [PI_Ease_Access_Clinic] | [PI] Facility Environment, Healthy/Sick Separation, Written Leaflets & Staff Respect [PI_Service_Quality_Respect] | [PI] Institutional Reminder & Recall Systems [PI_Reminder_Recall] | [PI] Caregiver Proactive Scheduling & Stockout Workarounds [PI_Caregiver_Self_Tracking]]
* **4.2.4 Direction of Influence [barrier_or_driver]:** [Select one: Barrier (Inhibits Uptake / Causes Delay or Refusal) [barrier] | Driver / Enabler (Facilitates Timely Uptake) [driver] | Mixed or Neutral Factor [mixed_neutral]]
* **4.2.5 Vaccination Subgroup Associated with Factor [affected_vax_group]:** [Select all that apply: Fully Vaccinated On Time [fully_vaccinated] | Delayed or Partially Vaccinated (Under-Vaccinated / Drop-out) [delayed_partial] | Unvaccinated / Zero-Dose (or Birth Doses Only) [unvaccinated_zerodose] | General Sample (Not Disaggregated by Vaccination Status) [general_unspecified]]
* **4.2.6 Motivational / Delay Subgroup Profile [hesitancy_subprofile]:** [Select one: Timely Acceptance (Fully Vaccinated) [accepting_full] | Subgroup 1: Accepting of Vaccines but Delayed by Disorganization or Clinic Hours [logistical_delay] | Subgroup 2: Vaccine-Hesitant Postponer (Intends to Vaccinate When Child is Older/Stronger) [hesitant_postponer] | Active Ideological Refuser (No Intention to Ever Vaccinate) [entrenched_refuser] | Not Disaggregated by Subgroup [not_disaggregated]]
* **4.2.7 Population Stratum Associated with Factor [affected_pop_stratum]:** [Select all that apply: Urban Residents [urban_pop] | Rural Residents [rural_pop] | Roma Community [roma_pop] | Healthcare Providers [hcw_group] | General / All Participants [all_general]]
* **4.2.8 Specific Vaccien(s) Linked to Barrier [specific_antigens_linked]:** [Select all that apply from antigen_list; select Routine Childhood Immunization (General / Full Schedule) [routine_general] if not vaccine-specific]
* **4.2.9 Verbatim Supporting Quote or Qualitative Summary [verbatim_quote_qual]:** [Paste exact text fragment from primary study or 'Not applicable']
* **4.2.10 Quantitative Metric for BeSD Construct (if measured) [quant_metric_besd]:** [E.g., '% agreeing', 'Mean score', 'aOR (95% CI), p-value' or 'Not reported']
* **4.2.11 Exact Source Location (Page, Table, Quote ID) [besd_source_anchor]:** [E.g., 'Page 3026, Table 2, Quote M3']

#### Module 5: Public Health Interventions & Mitigation Strategies [grp_interventions]

* **5.1 Does this study evaluate or propose a public health mitigation strategy? [has_intervention]:** [Select one: Yes [yes] | No [no]]

##### Intervention / Mitigation Strategy Record [interventions_repeat] — Record #1 (Repeat for each intervention/strategy if 5.1 = Yes [yes])

* **5.2.1 Is the strategy empirically evaluated or author-recommended? [evaluation_status]:** [Select one: Empirically Implemented & Evaluated in Study [evaluated_empirical] | Implemented / Ongoing Rollout (Preliminary or Unassessed Impact) [ongoing_rollout] | Proposed / Recommended by Study Authors Based on Findings [author_recommended]]
* **5.2.2 Strategy Complexity [standalone_vs_multi]:** [Select one: Standalone (Single-Component) Strategy [standalone] | Multicomponent (Co-Implemented) Strategy [multicomponent]]
* **5.2.3 Intervention Category (3ie & WHO BeSD Taxonomy) [intervention_typology]:** [Select all that apply: Caregiver Education, Media Campaigns, or Cash/Material Incentives [INT_Caregiver_Info_Inc] | Reminder/Recall Systems (SMS, Phone, App, Stickers, MCH Handbook) [INT_Digital_Reminder] | Provider IPC/Technical Training, PBF, Extended Hours, Outreach, or Tender Reform [INT_Provider_System] | Community/Religious Leader Engagement or Mandate Enforcement [INT_Community_Policy]]
* **5.2.4 BeSD Domain(s) Targeted by Intervention [targeted_besd_domains]:** [Select all that apply: 1. Thinking and Feeling [thinking_feeling] | 2. Social Processes [social_processes] | 3. Motivation [motivation] | 4. Practical Issues [practical_issues]]
* **5.2.5 Detailed Description of Intervention & Implementation [intervention_description]:** [Include delivery actor, channel, frequency, and target group, with verbatim details]
* **5.2.6 Overall Direction of Effect on Acceptance/Uptake [overall_effect_direction]:** [Select one: Positive (Statistically or Clinically Significant Increase in Acceptance/Uptake) [positive] | Negative (Decrease in Acceptance/Uptake) [negative] | Neutral / Statistically Insignificant Effect [neutral_insig] | Mixed Effect Across Subgroups, Vaccines, or Timepoints [mixed] | Not Quantitatively Evaluated (Qualitative or Proposed Strategy) [not_evaluated]]
* **5.2.7 Quantitative Effect Size / Outcome Metric [quant_effect_size]:** [E.g., 'DTP3 increased from 72.8% to 80.2%; aOR, CI, p-value' or 'Not reported']
* **5.2.8 Documented Operational Implementation Barriers [impl_barriers]:** [E.g., 'staff burnout, funding limits, lack of cold chain' or 'Not reported']
* **5.2.9 Exact Source Location (Page, Table, Paragraph) [int_source_anchor]:** [Exact page, table, or paragraph]

#### Module 6: HITL Verification & Quality Notes [grp_audit]

* **6.1 Have 100% of extracted numerical values been verified against source tables/text? [hitl_quant_verified]:** Yes [yes]
* **6.2 Reviewer Reflexive Diary / Methodological Notes [reviewer_reflexive_memo]:** [Record contextual observations, denominator issues, or coding edge cases]
* **Data Extraction End Time [end]:** [YYYY-MM-DD hh:mm am/pm]
