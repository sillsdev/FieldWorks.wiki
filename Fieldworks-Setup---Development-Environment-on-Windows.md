# FieldWorks Setup for Development #
# Environment on Windows #

`$FWROOT` in the text below simply stands for the root directory of the FieldWorks source tree.

... more to come here ...

## Visual Studio 2010 ##

Install Visual Studio 2010.

...

### Install FwNAntVSPackage ###

In `$FWROOT\Bin\VS Addins` you'll find the VS package `FwNantVSPackage.vsix` that will add a toolbar to Visual Studio allowing to do a NAnt build of FieldWorks within Visual Studio. Install the package by double clicking `FwNantVSPackage.vsix`.

This also includes an update mechanism - the first time you start Visual Studio some additional addins and templates for use with FieldWorks development will be installed.

### Configure Visual Studio ###

1. Setup team settings for FieldWorks development:  
Select "Tools/Options"
    * Environment/Import and Export Settings  
        Check "Use team settings file"  
        In the textbox below select file `$FWROOT\Bin\VS Addins\FwSettings2010.vssettings`
2. ReSharper settings (if you have R# installed):  
Select "Resharper/Options"
    * Languages/Common/Code Style Sharing  
       Check "Shared accross the team, per solution"

## Using shared settings for ReSharper ##
You'll find a R# settings file in `$FWROOT\FW.6.1.ReSharper` (and `$FWROOT\FW.6.0.ReSharper` for the older version of ReSharper). If you save your solution in VS as `$FWROOT\FW.sln` the shared settings will automatically be picked up.

Alternatively you can copy the file and give it the same name as your solution with an extension of `.6.1.ReSharper`.

Or you can import the settings (select "Resharper/Options", Languages/Common/Code Style Sharing, Import button).

However, the first option has the advantage that ReSharper will pick up any changes that might be made to the shared settings file.