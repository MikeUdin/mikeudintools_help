---
description: how to write user scripts for Batch Processor plugin
---

# User Scripts

**Batch Processor** allows you to run a custom Python 3 script for each document in the queue. With the standard plugin package you will find several ready-to-use scripts in `res/scripts/` that demonstrate how to extend plugin functionality with the _Cinema 4D Python API_:

* `Demo User Script.py` — basic template with `UserScriptDialog` and `main(data)`.
* `Add Info To Scene.py` — adds Annotation Tag / Project Info to processed scenes.
* `Create Animated Sequence.py` — combines queued files into an animated sequence in the active document.
* `Extrude AI Spline.py` — extrudes imported vector splines using configurable settings.
* `Find Replace.py` — finds and replaces object names across scenes.
* `Merge To Active Document.py` — merges queued files into the active document (no options dialog).

In **Batch Processor v2.0.0**, if a script defines a `UserScriptDialog(gui.SubDialog)` class, click **Script Options...** next to the **Script Path** field in the **Export options** tab to open its settings in a dedicated window. Existing v1.x scripts that follow the `UserScriptDialog` + `main(data)` convention remain compatible (updated for Cinema 4D 2023+ Python 3 syntax).

Below is an example of a simple script; all details are explained in the comments.

![Example User Script Output](<../.gitbook/assets/image (2).png>)

{% code title="res/scripts/Demo User Script.py" %}
```python
import c4d
from c4d import gui

'''
Batch Processor User Script Basic Example
Please follow the code comments
https://mikeudin.net/


To add a User Script dialog make sure:
1. Your dialog is based on gui.SubDialog class
2. Class must have the name 'UserScriptDialog'
3. Class must have a class variable 'user_script_container' to store all data in it
4. Script must have a 'main' function that will be executed by Batch Processor
5. 'user_script_container' from dialog will be used as input argument for 'main' function
6. Forbidden Functions: Avoid blocking GUI calls inside main() (e.g. modal dialogs)
'''

class UserScriptDialog(gui.SubDialog):
    """
    A SubDialog to display script parameters in the Script Options window.
    """

    STRING_FIELD = 2000
    INT_FIELD = 2001

    # define user_script_container as dictionary
    user_script_container = dict()

    def CreateLayout(self):
        # Add your dialog GUI elements as described in the Cinema 4D Python API
        # Please use methods compatible with Cinema 4D 2023+ Python 3 API

        bc = c4d.BaseContainer()
        bc.SetBool(c4d.QUICKTAB_BAR, True)
        bc.SetString(c4d.QUICKTAB_BARTITLE, 'Script Options')
        self.AddCustomGui(1000, c4d.CUSTOMGUI_QUICKTAB, '', c4d.BFH_SCALEFIT, 0, 0, bc)

        if self.GroupBegin(1001, flags=c4d.BFH_SCALEFIT | c4d.BFV_TOP, cols=2, rows=1, title='Script Options'):
            self.GroupSpace(15, 6)
            self.GroupBorderSpace(15, 5, 15, 10)

            self.AddStaticText(1002, c4d.BFH_LEFT, name='My String Data')
            self.AddEditText(self.STRING_FIELD, c4d.BFH_SCALEFIT | c4d.BFV_SCALEFIT, 0, 10)

            self.AddStaticText(1003, c4d.BFH_LEFT, name='My Integer Data')
            self.AddEditNumberArrows(self.INT_FIELD, c4d.BFH_LEFT | c4d.BFV_SCALEFIT, 80, 10)

            self.GroupEnd()

        return True

    def Command(self, id, msg):
        # Assign data to 'user_script_container' variable on any user GUI interaction
        if id in {self.STRING_FIELD, self.INT_FIELD}:
            self.user_script_container['int'] = self.GetInt32(self.INT_FIELD)
            self.user_script_container['string'] = self.GetString(self.STRING_FIELD)

        return True

# On execution 'user_script_container' will be used as input argument for 'main' function.
# If User Script does not contain a dialog, 'main' function will be executed without arguments.

def main(data):
    '''
    Batch Processor adds some global variables to User Script:

    doc - reference to the processed document, type: c4d.BaseDocument
    doc_index - document index in the Jobs Queue, type: int
    docs_total - total number of documents in the Jobs Queue, type: int

    op - Active Object of processed document, type: c4d.BaseObject
    mat - Active Material of processed document, type: c4d.BaseMaterial
    tp - Particle System of processed document, type: c4d.modules.thinkingparticles.TP_MasterSystem
    '''

    # All printed output is captured in the plugin Log tab
    print('Processed Document Index {0} from {1}'.format(doc_index, docs_total))
    print('Document name:', doc.GetDocumentName())
    print('Document path:', doc.GetDocumentPath())
    print('Document Active Object is {0}'.format(op))

    print('My String data', data.get('string', ''))
    print('My Integer data', data.get('int', 0))

    if 3 < doc_index < 7:
        # If index of processed document is 4, 5, or 6
        # User Script raises an error
        raise Exception('Error!')
```
{% endcode %}
