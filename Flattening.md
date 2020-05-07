# SCALPEL-Flattening: Flattening Structure

[SCALPEL-Flattening](https://github.com/X-DataInitiative/SCALPEL-Flattening) is a library part of the SCALPEL3 framework. This library, based on Apache Spark, denormalizes Système National des Données de Santé (SNDS) data to accelerate concept extraction when using [SCALPEL-Extraction](https://github.com/X-DataInitiative/SCALPEL-Extraction).

* Convert: applies the schema to the input CSV files, checking their consistency with the data, performing eventual type conversions and finally processing columns formats if necessary(for example: addMoleculeCombinationColumn in IR_PHA_R)
* Join: performs the joins the many input tables to produce a single big table per database. The joins are performed over by time slices to ensure the scalability of this process. When all the slices are joined, they are concatenated to result in the desired flat table. The size of the time slice can be configured.


# SCALPEL-Flattening: Flattening Concepts

The following table describes all the available Concepts used in [SCALPEL-Flattening](https://github.com/X-DataInitiative/SCALPEL-Flattening).

| | |  | 
| --------------------- | ------------- | -------------|
|Single Table |Raw data issued by Caisse Nationale d'Assurance Maladie (CNAM) (the data producer and maintainer), from their SQL databases, in CSV format, and accumulated year by year. Each CSV file representing a table. SCALPEL-Flattening converts such tables to Apache Parquet files, that is single table|ER_PRS_F, ER_PHA_F, ER_CAM_F, ER_ETE_F, ER_UCD_F =>**DCIR** MCO_C, MCO_A, MCO_B, MCO_D, MCO_UM =>**PMSI_MCO** MCO_CSTC, MCO_FMSTC, MCO_FASTC=>**PMSI_MCOCE** HAD_A, HAD_B, HAD_C, HAD_D, HAD_MED, HAD_MEDATU=>**HAD** SSR_C, SSR_B, SSR_CCAM, SSR_D, SSR_CSARR, SSR_MED, SSR_MEDATU=>**SSR** SSR_FASTC, SSR_CSTC, SSR_FBSTC, SSR_FCSTC, SSR_FMSTC=>**SSR_CE**|
|Flat Table |The flattening joins a group of single tables to produce a final table(flat table) for each of them, and then save it as Parquet files|DCIR, PMSI_MCO, PMSI_MCOCE, HAD, SSR, SSR_CE|
|Reference Table |such as IR_PHA_R, IR_BEN_R, IR_IMB_R, containing code mappings (for drugs, acts, diagnoses, etc) are not like other single tables accumulated year by year and are not forced to be included in the flattening for now|IR_PHA_R, IR_BEN_R, IR_IMB_R|

# SCALPEL-Flattening:  Metadata JSON format
Flattening produces a metadata file in the Json format that contains the paths of data output. That JSON will be used as input in the [Flattening Stats API](https://github.com/X-DataInitiative/SCALPEL-Analysis/wiki/FlatteningStats)

```
{
  "class_name" : spark job name,
  "start_timestamp" : start_timestamp,
  "end_timestamp" : end_timestamp,
  "operations" : [ {
    "output_table" : table name,
    "output_path" : output path,
    "output_type" : "single_table|flat_table",
    "sources" : list of input paths
    "join_keys" : list of join keys
  }
...
]
}
```