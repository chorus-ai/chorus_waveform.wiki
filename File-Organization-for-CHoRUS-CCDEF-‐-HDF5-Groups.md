**Work in progress**

Based on CCDEF format, specifically [data format](https://conduitlab.github.io/ccdef/format.html) and [groups](https://conduitlab.github.io/ccdef/groups.html).

## Root Group Structure
### /numerics and /waveforms groups
HDF5s are organized into groups and datasets, much like files and folders in hierarchical file systems. Notation is borrowed from file system paths. We will follow CCDEF for the continuous monitoring data. The root group '/' contains two subgroups, '/numerics' and '/waveforms'. Each contains a set of datasets corresponding to Waveform and Numeric/Vital Sign data. 

### /mapping dataset
In CCDEF, an optional root group '/mapping' dataset is allowed. For CHoRUS, sites are connected enough that we can define a standard vocabulary for signals to be implemented during the conversion process. This renders the mapping table entirely optional; it could be useful to map signals (even with standard names) to standard codes (i.e. LOINC) when possible and store this data within the file.

### /clinical group
CCDEF also includes a '/clinical' group in the standard. Ordinarily, this would hold linked information from the EHR, but we are storing that information in OMOP. Deeper links between the CCDEF and OMOP representations are possible and useful, to be determined in collaboration with OHDSI representatives.

### File metadata to record at root group:
* File start/stop, timezone information if datetimes
* HDF5 version
* Converter build information?
* CCDEF version

## Waveform/Numerics structure
### Channel datasets
Each channel group ('/waveforms' and '/numerics') contains a set of datasets, each corresponding to a specific data stream. According to CCDEF, waveforms are designated as  For instance, a heart rate vital sign would be '/numerics/HR', while a ECG-III lead would be '/waveforms/ECG-III'. Generally, CCDEF defines a waveform as any periodic signal recorded faster than 50Hz, while a numeric signal is anything slower than 50Hz. Practically, numerics will be continuous vital signs from the bedside monitors, while waveforms will be the underlying waveforms available from the bedside monitors.

### File metadata to record in channel group: 

## To Add
* derived signals?
