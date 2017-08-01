noWorkflow uses the AST module to store static and dynamic fine-grained provenance into an sqlite database (/.noworkflow/db.sqlite).

noWorkflow runs on Python v3.5

The file sqlite_to_json.py queries the noWorkflow database for information and converts this information to a Prov-JSON format that can be read by DDG Explorer. It also uses this information to record relevant information about the Python script into the hashtable to allow for workflow provenance. Like RDataTracker, it stores intermediate datasets in directories in the data directories.

Workflows

The function write_to_hashtable records file IO for the script to the ~/.ddg/hashtable.json file every time sql_to_json is run with a trial_number. Therefore, Python scripts can be linked to each other and to R scripts. Use the Display file workflow option to display workflows, and click on the script nodes to see the individual script DDGs.

***

Usage Notes

Use the pandas module (https://pypi.python.org/pypi/pandas/) instead of the csv module for reading and writing to files. See the files write_pandas.py and read_pandas.py in the project_demo directory for example usage of the pandas module. See Issue 9. https://github.com/End-to-end-provenance/python_tools/issues/9

Run the file sql_to_json.py without arguments to get a usage message.

Early version of workflows: If sql_to_json.py is run with multiple trial numbers separated by spaces, a different type of Python workflow is shown. In this version, the script nodes are expandable. When clicked on, the script expands instead of being opened in a new window in DDGExplorer. This approach was abandoned in favor of the larger-scale hashtable approach so that R and Python workflows could be made. Use the scripts for testing Python to Python workflows (see the use cases readme) to see this functionality.

***

Implementation

Sql_to_json.py takes a trial number as an input. 

1. It obtains the relevant file paths to find the script itself, as well as the paths to the sqlite database and the output file (get_paths). 

2. It uses the trial number to query the sql database for a list of steps associated with that trial, the file accesses, and the starting and ending step numbers of functions and loops (get_info_from_sql, get_loop_locations). 

  * It associates lines in the script with numbers to facilitate process node labels (get_script_file and get_script_line_dict).

3. It uses this information to write entries to a nested dictionary in Prov-JSON format (write_json). 

a. It initializes a template for the prov-JSON format (make_template) and data structures that will be used later.

b. For each step in the list of steps obtained from the database:

i. Ends a loop if needed

ii. Starts a function or loop if needed

iii. Makes a process node

iv. Makes 2 special checks

* Check_input_files_and_add makes sure that all input files are detected. noWorkflow does not detect input files that are accessed without using the syntax “with open(input_file_path) as f.” This function adds the missing file to the dictionary files so that it can be added as normal in the next step.

* Check_input_intermediate_value_and_add makes sure that there is an intermediate data value before all calls to pandas.write_csv to ensure a high level of granularity to facilitate debugging. noWorkflow might not detect intermediate values if there has not been a recent assignment to a new dataframe.

v. Checks for file accesses

vi. Adds an intermediate data value and “wasGeneratedBy” edge if needed

  * Uses get_data_frame to get the format of the intermediate dataset as a pandas dataframe for easier visualization in DDGExplorer.

vii. Adds an informs edge between sequential process nodes

viii. Ends a function if needed



c. Adds Finish nodes for any open loops or functions and the script node.

d. Adds “used” edges from intermediate data values to process nodes that depend on them (get_intermediate_data_dependencies_from_sql, make_intermediate_data_dependencies).

  * Next, it uses the file accesses to write to the hashtable located at ~/.ddg/hashtable.json to allow for scripts to be combined into workflows (write_to_hashtable).

4. Finally, it writes the dictionary to the output file path (write_json).

***

Issues and Future Work

See noWorkflow in the use cases directory for examples. (https://github.com/End-to-end-provenance/eep-usecases)

Script --> Issue

mrt/mrt_split_file.py -->Why does line 12, line=line.decode("utf-8") make so much data? The DDG is too large to be opened in DDGExplorer without crashing.

mrt/mrt_without_split.py --> Issue 8

See issues 2 and 3 for future work.