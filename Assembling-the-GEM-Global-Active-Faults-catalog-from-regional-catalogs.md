The GEM Global Active Faults catalog is created by a Python script, [`assemble_catalogs.py`](https://github.com/GEMScienceTools/gaf-processing/blob/master/scripts/assemble_catalogs.py), that reads in GIS files of fault traces for different regions, modifies the attributes a bit, and stitches them together.  It's a pretty quick and simple process, and the addition of new catalogs doesn't take *too* much time; the main task here is coding the logic for attribute manipulation.

## Process overview

The `assemble_catalogs.py` script does a few things:
1. Reads in a text file, [`master_df_schema.csv`](https://github.com/GEMScienceTools/gaf-processing/blob/master/master_df_schema.csv), that has all of the columns of the final dataset, and makes a Pandas DataFrame out of it.
2. Reads in a JSON document, [`regional_catalog_header_matching.json`](https://github.com/GEMScienceTools/gaf-processing/blob/master/scripts/regional_catalog_header_matching.json), that describes the correspondence of attribute (column) names between the `master_df` and the regional catalog. This becomes a `dictionary`, with the `master_df` column as the keys and the regional catalog column as the values.
3. Reads in a configuration file [`catalog_process_config.ini`](https://github.com/GEMScienceTools/gaf-processing/blob/master/scripts/catalog_process_config.ini) that lists the catalogs to be processed, the paths to the regional catalog files, the name of the catalog in the `regional_catalog_header_matching.json` file, the name of the catalog (i.e. the attribution) in the final master file, and the name of a function describing any additional processing done on the catalog to ensure compatibility between the source and master attribute columns.
4. Loops over the catalogs listed in the `catalog_process_config.ini` file, reads the regional catalogs as GeoPandas DataFrames, processes the columns if necessary, and then merges the regional dataset with the `master_df` dataset via the dictionary made from the `regional_catalog_header_matching.json`.
5. Writes the `master_df` to final GIS files in a few formats.

## Adding new datasets

It's reasonably straightforward to add a new dataset to the master dataset. The steps are:
1. Add the `catalog name` to the list of catalogs to be processed in the `catalog_process_config.ini` file, and add an entry to the `catalog_process_config.ini` file, with the format
```ini
[catalog_name]
gis_file = /path/to/file
header_match_key = (name in JSON file)
catalog_name = (regional catalog name for attribution in final catalog)
extra_processing = (name of function to process dataset, optional)
```

2. Add an entry into the `regional_catalog_header_matching.json` file. This
is simply a set of pairs of attributes (column names), with the `master_df` columns on the
left (as keys) and the regional dataset column names on the right (as values).
The possibilities are given below. If the regional dataset doesn't have an
attribute, omit it from the entry. Everything but `geometry` (which is required
for any GIS line) is optional. The entries don't have to be in this order.
See [*make column description*] for more information on the definition and format of each column.
```json
    "catalog_name": {
        "geometry": "(geometry col)",
        "accuracy": "(accuracy col)",
        "average_dip": "(average dip col)",
        "activity_confidence": "(is active col)",
        "name": "(name col)",
        "dip_dir": "(dip direction col)",
        "downthrown_side_dir": "(downthrown side col)",
        "last_movement": "(year of last slip col)",
        "net_slip_rate": "(net slip rate col)",
        "strike_slip_rate": "(strike slip rate col)",
        "vert_slip_rate": "(vertical slip rate col)",
        "fz_name": "(fault zone col)",
        "slip_type": "(kinematic slip type col)",
        "average_rake": "(average rake col)",
        "reference": "(reference col)",
        "exposure_quality": "(exposure quality col)",
        "epistemic_quality": "(epistemic quality col)",
        "shortening_rate": "(shortening rate col)",
        "notes": "(notes col)"
}
```

3. Write a set of python functions to process the data into the appropriate format for merging with the catalog. This is the most time-consuming part. There should be a master function called something like `process_{catalog_name}` which takes a GeoPandas DataFrame as the only argument, and calls additional functions for each particular processing step. All of these functions should be written in as a single `.py` file and saved in the [`utils`](https://github.com/GEMScienceTools/gaf-processing/tree/master/scripts/utils), and the master `process_{catalog_name}` function should be imported into the [`catalog_conversions`](https://github.com/GEMScienceTools/gaf-processing/blob/master/scripts/utils/catalog_conversions.py) module that does all of the processing, like `from .e_africa import process_e_africa`. The `process_{catalog_name}` function is to be listed as `extra_processing = process_{catalog_name}` in the `catalog_process_config.ini` file for that entry.

### Processing the regional column attributes
This step is going to be a bit different for each catalog, because it's totally dependent on the format of available information for each catalog. However, there will always be a submodule (a `.py` file) that will be used to do the processing, which has a main `process_{catalog_name}` function which runs the actual processing functions. A basic example is shown below:
```python

def process_e_africa(e_af_df):
    """
    Master processing function for the Macgregor AfricaFaults dataset
    (with only East African faults here). This simply runs all of the
    functions below and returns the updated database, ready to merge.
    """
    e_af_df['slip_type'] = e_af_df.apply(e_af_type_to_slip, axis=1)

    return e_af_df


def e_af_type_to_slip(row):
    """
    Returns a slip type consistent with the master database based
    on the fault type in the E. African database
    """
    slip = row['type']
    
    if slip == 'extensional':
        slip_type = 'Normal'
    elif slip == 'transform':
        slip_type = 'Strike-Slip'
    else:
        slip_type = None

    return slip_type
```


## Running the script
1. Run the `assemble_catalogs.py` script:
`ipython assemble_catalogs.py`
2. Rejoice!

