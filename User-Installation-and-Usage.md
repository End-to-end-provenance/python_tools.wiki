Python provenance in DDG Explorer depends on the project noWorkflow, installed via pip (https://pypi.python.org/pypi/noworkflow).

noWorkflow stores provenance in a database. The file sqlite_to_json.py converts this provenance to a format that can be read by the DDG Explorer application. 

Python scripts can be linked to each other and to R scripts. Use the Display file workflow option to display workflows, and click on the script nodes to see the individual script DDGs.

***

Installation
1. Install DDG Explorer.

  * https://github.com/End-to-end-provenance/DDG-Explorer

  * RStudio

    i. Packages-->install-->search for RDataTracker

    ii. library(RDataTracker)

2. Use conda to create a Python3.5 environment. 

      i. Install conda (https://conda.io/docs/install/quick.html#os-x-miniconda-install)

      ii. Create new environment with Python v3.5 (https://conda.io/docs/py2or3.html)

          conda create –-name python3.5 python=3.5 

          source activate python3.5

3. Install noWorkflow.

  * pip install noWorkflow. (https://pypi.python.org/pypi/noworkflow)

4. Get python_tools.

  * git clone https://github.com/End-to-end-provenance/python_tools 
 
***

Usage

[![Tutorial](https://img.youtube.com/vi/bfweSCcF1mc/0.jpg)](https://www.youtube.com/watch?v=bfweSCcF1mc "now to ddg")

Get the noWorkflow directory from https://github.com/End-to-end-provenance/eep-usecases. 

1. Remember to activate Python 3.5 environment by running:
    
        source activate python3.5 

2. Navigate to the project directory/scripts or wherever the script is located.

3. Run the script using noWorkflow. See https://github.com/gems-uff/noworkflow/wiki for more details on noWorkflow usage. 

        now run script.py

4. Run sql_to_json.py.

    i. Find the trial number in the database that corresponds to the desired script
      
         now list

      The output will look something like this:

      ![](https://user-images.githubusercontent.com/15007454/28838443-59494068-76be-11e7-916f-43987a65d2e8.png)

      first.py has trial number 1.

      Once more scripts have been run, it will look something like this:

      ![](https://user-images.githubusercontent.com/15007454/28838255-d98bf3a2-76bd-11e7-8c4c-54e1ef77882b.png)

      Find the desired script name and the associated trial number in the list. If there are multiple entries in the list for the same script, use the most recent trial number. For example, to record provenance for last.py, use trial number 3.

      If a trial does not have a Finish time, like trial 2 in the next example, the tool will not work.

      ![](https://user-images.githubusercontent.com/15007454/28838254-d988c196-76bd-11e7-88ca-c65211103457.png)

   ii. Use the trial number and sql_to_json to translate the provenance. 

          python /path/to/python_tools/noWorkflow/sql_to_json.py <trial_num>

   iii. The output path will be printed: project_directory/python_prov/script.json

5. Open the DDG in DDG Explorer

• Open from file option

• Display file workflow option

Usage Notes

Use the pandas module (https://pypi.python.org/pypi/pandas/) instead of the csv module for reading and writing to files. See the files write_pandas.py and read_pandas.py in the project_demo directory for example usage of the pandas module. See Issue 9. https://github.com/End-to-end-provenance/python_tools/issues/9