# Configuration files

miresearch makes use of configuration (*.conf) files for customisation. 

One can use multiple conf files and may even pass a conf file as a commandline argument for "codefree" manipulation. 

miresearch looks for conf files at: 
```python
os.path.join(rootDir,'miresearch.conf'), # this is the default 'miresearch.conf' included at installation
os.path.join(os.path.expanduser("~"),'miresearch.conf'),
os.path.join(os.path.expanduser("~"),'.'+'miresearch.conf'), 
os.path.join(os.path.expanduser("~"), '.config','miresearch.conf'),
os.environ.get("MIRESEARCH_CONF", '')
```

The default 'miresearch.conf' file looks like this: 
```conf

[DEFAULT]
debug=False

data_root_dir=
subject_prefix = 

# Choose: HARD, SOFT, NONE
anon_level = NONE

class_path = 
stable_directory_age_sec=60
directories = [["RAW", "DICOM"], "META"]

[app]
# Override DEFAULT parameters here

[parameters]
# Add application specific parameters here
```

Important features to take note of:
- _class_path_ Can point to a custom class that subclasses _mi_subject.AbstractSubject_
  - this should be formed like this: my_module.mySubClass 
    - my_module is a my_module.py file found in your PYTHONPATH
    - mySubClass is the custom class, found in the my_module.py file, which subclasses mi_subject.AbstractSubject
- Anything under parameters will be save to a dictionary for use within your _mySubClass_
  - To use:
    - add the following import statement to your _my_module.py_ file:
      - from miresearch.mi_config import MIResearch_config
    - add your variables to one of the '_miresearch.conf_' files listed above (or to a .conf file you pass in as a commandline option) see [custom conf file below](#2-Custom-CONF-file)
    - access your variables:
      - `MIResearch_config.parameters[extra_data_path]`
      - **NOTE** the _MIResearch_config.parameters_ dictionary will also contain all default parameters and their default values. 

A basic, yet complete, example customisation is seen below with a [custom subclass](#2-Custom-Subclass) and a [custom conf file](#2-Custom-CONF-file). 

In addition a linux _systemd_ service file is included [systemd service for miresearch](#2-Systemd-Service-For-miresearch). 

**Note:** not only does the custom subclass override methods from the _mi_subject.AbstractSubject_ parent class, it also adds additional options to the commandline interface provided by mirsearch.  

## Custom Subclass

Following is a custom subclass of _mi_subject.AbstractSubject_ . Full functionality is not filled out but basic potential is described. 


## Custom CONF file

```conf
[parameters]
storage_path = /path/to/storage/
extra_data_path = /path/to/data/
```
