<div align="right">
  <b>English</b> | <a href="./Conception-et-Modélisation-de-la-Base-de-Données">Français</a> | <a href="./Diseño-y-Modelado-de-la-Base-de-Datos">Español</a>
</div>

# Database Design and Modeling

This page details the complete design process that led to the final database structure for the DMI project, from the abstract conceptual model to the physical implementation.

---

## 1. Conceptual Step: The Conceptual Data Model (CDM)

The initial phase involved analyzing business requirements to create a **Conceptual Data Model (CDM)** using the Merise method. This model focuses on functional semantics by identifying entities, their relationships, and their cardinalities, independent of any technical constraints.

<a href="https://github.com/user-attachments/assets/b53c7b83-2227-403a-a833-98af89a1cd0e">
  <img src="https://github.com/user-attachments/assets/b53c7b83-2227-403a-a833-98af89a1cd0e" alt="CDM Diagram for the DMI project" width="1100" style="max-width:100%;">
</a>

---

## 2. Logical Step: The Logical Data Model (LDM)

The CDM was then translated into a relational **Logical Data Model (LDM)**. This step formalizes the structure of the future tables, defines primary keys, and transforms relationships into foreign keys, notably by creating junction tables for many-to-many relationships.

Here is the textual LDM that served as the blueprint for creating the tables. **Note: Table and attribute names are in French, matching the source code.**

### I. Référentiels Généraux et Types Indépendants

1.  `ADRESSE`(<u>id_adresse</u>, rue, code_postal, ville)
2.  `TYPE_PRO`(<u>id_type_pro</u>, libelle)
3.  `SPECIALITE`(<u>id_specialite</u>, libelle)
4.  `TYPE_ACTE_REFERENTIEL`(<u>id_type_acte</u>, libelle, est_chirurgical)
5.  `TYPE_EXAMEN`(<u>id_type_examen</u>, libelle)
6.  `MEDICAMENT`(<u>id_medicament</u>, nom, dosage_unitaire, forme)
7.  `PATHOLOGIE`(<u>id_pathologie</u>, code, libelle)
8.  `TYPE_SORTIE`(<u>id_type_sortie</u>, libelle)
9.  `ALD`(<u>id_ald</u>, libelle)
10. `FACTEUR_RISQUE`(<u>id_facteur</u>, libelle)
11. `TYPE_SENSIBILITE`(<u>id_type_sensibilite</u>, libelle)
12. `PRODUIT_SANGUIN`(<u>id_produit_sanguin</u>, libelle)
13. `TYPE_ANTECEDENT`(<u>id_type_antecedent</u>, libelle)
14. `TYPE_REPRESENTANT`(<u>id_type_representant</u>, libelle)
15. `TYPE_ANESTHESIE`(<u>id_type_anesthesie</u>, libelle)

### II. Structures Organisationnelles (Établissements, Services)

16. `ETABLISSEMENT`(<u>id_etablissement</u>, nom)
17. `ADRESSE_ETAB`(<u>id_adresse_etab</u>, rue, code_postal, ville, #id_etablissement)
18. `SERVICE`(<u>id_service</u>, libelle, #id_etablissement, #id_responsable)

### III. Acteurs (Professionnels, Patients, Représentants)

19. `PROFESSIONNEL`(<u>id_professionnel</u>, nom, prenom, numero_rpps, #id_type_pro, #id_service)
20. `PROFESSIONNEL_SPECIALITE`(<u>#id_professionnel, #id_specialite</u>)
21. `PATIENT`(<u>id_patient</u>, numero_ss, nom, prenom, date_naissance, sexe, telephone, email, profession, groupe_sanguin, ville_naissance, #id_medecin_traitant, #id_adresse)
22. `REPRESENTANT_LEGAL`(<u>id_representant</u>, nom, prenom, telephone, date_debut_mandat, date_fin_mandat, reference_document, commentaires, #id_adresse, #id_type_representant)
23. `EST_REPRESENTE_PAR`(<u>#id_patient, #id_representant</u>)

### IV. Informations Patient Stables ou Générales

24. `TIERS_PAYEUR`(<u>id_tiers_payeur</u>, type, nom, code)
25. `PATIENT_TIERS_PAYEUR`(<u>#id_tiers_payeur, #id_patient</u>, num_contrat, niveau_couverture, date_fin_validite)
26. `PATIENT_ALD`(<u>#id_ald, #id_patient</u>, date_diagnostic, date_fin_prise_en_charge)
27. `PATIENT_FACTEUR_RISQUE`(<u>#id_patient, #id_facteur</u>, date_debut, date_fin, intensite)
28. `ANTECEDENT`(<u>id_antecedent</u>, description, date_debut, date_fin, #id_patient, #id_type_antecedent)
29. `SENSIBILITE`(<u>id_sensibilite</u>, substance, description, date_signalement, date_fin, #id_patient, #id_type_sensibilite)
30. `VACCINATION`(<u>id_vaccination</u>, nom_vaccin, date_injection, #id_patient)
31. `MESURE_CORPORALE`(<u>id_mesure</u>, date_mesure, poids, taille, ta_systolique, ta_diastolique, glycémie, #id_patient)

### V. Événements Cliniques Ponctuels ou Transverses

32. `PRESCRIPTION`(<u>id_prescription</u>, date_prescription, #id_patient, #id_prescripteur, #id_hospitalisation)
33. `LIGNE_PRESCRIPTION_MEDICAMENT`(<u>id_ligne_medicament</u>, quantite, posologie, duree_traitement_jours, nombre_renouvellements, #id_prescription, #id_medicament)
34. `LIGNE_PRESCRIPTION_ACTE`(<u>id_ligne_acte</u>, nombre, #id_prescription, #id_type_acte)
35. `EXAMEN`(<u>id_examen</u>, date_examen, date_resultats, #id_patient, #id_type_examen, #id_professionnel_realisateur, #id_professionnel_prescripteur, #id_service, #id_hospitalisation)
36. `COMPTE_RENDU_EXAMEN`(<u>id_compte_rendu</u>, contenu, date_redaction, date_signature, statut, type_document, #id_examen, #id_redacteur)
37. `ACTE_REALISE`(<u>id_acte</u>, date_debut, date_fin, commentaires, #id_patient, #id_type_acte, #id_professionnel_realisateur, #id_hospitalisation)
38. `COMPTE_RENDU_OPERATOIRE`(<u>id_cr_op</u>, date_redaction, contenu, #id_acte)
39. `ANESTHESIE`(<u>id_anesthesie</u>, date_heure_debut, date_heure_fin, commentaires_per_op, conclusion_post_op, #id_professionnel, #id_acte_realise, #id_type_anesthesie)
40. `CONSENTEMENT`(<u>id_consentement</u>, date_signature, #id_patient, #id_acte_realise)
41. `DIAGNOSTIC_PATHOLOGIE`(<u>#id_pathologie, #id_patient</u>, statut, date_diagnostic)
42. `RECOMMANDATION`(<u>id_recommandation</u>, date_envoi, contenu, #id_patient, #id_professionnel_emetteur, #id_professionnel_destinataire)
43. `OPPOSITION_ACCES`(<u>id_opposition_acces</u>, type_donnee, date_opposition, motif, #id_patient, #id_professionnel)

### VI. Événements Spécifiques à l'Hospitalisation

44. `HOSPITALISATION`(<u>id_hospitalisation</u>, num_dossier, date_debut, date_fin, motif, lettre_admission_contenu, conclusion_evaluation_initiale, compte_rendu_sortie, destination_sortie, fiche_liaison_infirmiere, #id_patient, #id_service, #id_type_sortie)
45. `TRANSFUSION`(<u>id_transfusion</u>, groupe_sanguin_produit, date_transfusion, #id_hospitalisation, #id_produit_sanguin, #id_patient)
46. `NOTE_SOIN_INF`(<u>id_note_soin</u>, date_soin, description, #id_patient, #id_professionnel, #id_hospitalisation)


---

## 3. Physical Step: The Physical Data Model (PDM)

Finally, the LDM is physically implemented in the Oracle RDBMS. This step gives rise to the **Physical Data Model (PDM)**, which is the concrete and technical representation of the schema.

This translation is not a simple copy; it involves Oracle-specific design choices to ensure the performance, robustness, and maintainability of the database:

-   **Translation of data types** from logical to physical types optimized for Oracle (`NUMBER`, `VARCHAR2(n)`, `DATE`, `CHAR(1)`).
-   **Automatic ID generation** via Oracle `SEQUENCES`, associated with primary key columns using the `DEFAULT ... NEXTVAL` clause to simplify insertions.
-   **Rigorous definition of constraints** (`PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `CHECK`) via `ALTER TABLE` statements to separate structure creation from integrity rule definition.
-   **Physical storage optimization** by explicitly assigning tables to the `DATA_DMI` tablespace and their indexes to the `INDEX_DMI` tablespace, a best practice for separating data and index I/O.

All of these rules are codified in the **`create_table.sql`** script, which is the true construction plan for the database.

### Example of LDM to SQL Translation

To illustrate the transition from the LDM to the SQL implementation, here is how the `PATIENT` entity is created and constrained in the `create_table.sql` script. It shows the choice of data types, the link to the sequence, and the addition of unique, foreign key, and check constraints.

```sql
-- Sequence creation for the PATIENT primary key
CREATE SEQUENCE SEQ_PATIENT START WITH 1 INCREMENT BY 1;

-- PATIENT table creation with tablespace assignment
CREATE TABLE PATIENT (
    id_patient          NUMBER DEFAULT SEQ_PATIENT.NEXTVAL NOT NULL,
    numero_ss           VARCHAR2(15) NOT NULL,
    nom                 VARCHAR2(100) NOT NULL,
    prenom              VARCHAR2(100) NOT NULL,
    date_naissance      DATE NOT NULL,
    sexe                CHAR(1) NOT NULL,
    telephone           VARCHAR2(20),
    email               VARCHAR2(255),
    -- ... other columns
    id_medecin_traitant NUMBER NULL,
    id_adresse          NUMBER NOT NULL
) TABLESPACE DATA_DMI;

-- Adding constraints to the PATIENT table with index tablespace assignment
ALTER TABLE PATIENT ADD CONSTRAINT PK_PATIENT PRIMARY KEY (id_patient) USING INDEX TABLESPACE INDEX_DMI;
ALTER TABLE PATIENT ADD CONSTRAINT UK_PATIENT_NUMERO_SS UNIQUE (numero_ss) USING INDEX TABLESPACE INDEX_DMI;
ALTER TABLE PATIENT ADD CONSTRAINT CHK_PATIENT_SEXE CHECK (sexe IN ('M', 'F')); 
ALTER TABLE PATIENT ADD CONSTRAINT FK_PATIENT_ADRESSE FOREIGN KEY (id_adresse) REFERENCES ADRESSE(id_adresse);
ALTER TABLE PATIENT ADD CONSTRAINT FK_PATIENT_MEDTRAITANT FOREIGN KEY (id_medecin_traitant) REFERENCES PROFESSIONNEL(id_professionnel) ON DELETE SET NULL;