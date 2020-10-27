# File Types
`ns-flip` supports any combination of three types of files:
* **standard**: the same file will appear (but maybe with custom sections) in every generated code base.
* **custom static**: the number of files will vary from code base to code base, but are static.
* **custom dynamic**: the number of files will vary even within a single code base, being determined dynamically.

# Classifying Sample Files
If you are trying to create a template from a real sample code base, you will have to decide which of the above (if any) each file is.

If the classification of files in a sample code base that you are templating confuses you, ask these 3 questions.

1. Is exactly one of this file going to be in every generated code base?
    If so, then it is **standard**.

2. Will the template help to generate this file, or is it purely related to the custom logic (e.g. business logic) of the code base?
   
   If it's purely custom logic, then it's not relevant to the template, and therefore is not *any* of the above three file types. It should be placed into the `custom` directory for a generated version of the code base.  
   
   For instance, a file that defines a function called `calculateFeeForService`, it probably belongs in `custom` because that calculation is almost certainly relevant only to the particular sample base code.
   
3. Will the number of this type of file be known by the one who builds a code base *without* a dynamic query to a server?
    If so, then it's **static**.  
    
    Otherwise, it's **dynamic**.
    
    Another way of saying that is that if the ns file could have a specific list of instances for the file, then it's static.  For instance, a list of commands in a CLI would be static, because it shouldn't change depending on a database.  But a list of available products on a marketplace web app will probably be dynamic. 

After you've got a clarity about the files needed, return to [steps to create a template](Creating-Templates#classify-files).
