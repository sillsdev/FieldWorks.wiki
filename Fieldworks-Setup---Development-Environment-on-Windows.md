FieldWorks Setup - Development Environment on Windows
=====================================================

... more to come here ...

Visual Studio 2010
------------------
...
### Configure Visual Studio ###

1. Setup team settings for FieldWorks development:  
Select "Tools/Options"
    1. Environment/Import and Export Settings  
        Check "Uset team settings file"  
        In the textbox below select file `$FWROOT\Bin\VS Addins\FwSettings2010.vssettings`
2. ReSharper settings (if you have R# installed):  
Select "Resharper/Options"
    1. Languages/Common/Code Style Sharing  
       Check "Shared accross the team, per solution"

## Using shared settings for ReSharper ##
You'll find a R# settings file in `$FWROOT\FW.6.0.ReSharper`. If you save your solution in VS as `$FWROOT\FW.sln` the shared settings will automatically be picked up.

Alternatively you can copy the file and give it the same name as your solution.

Or you can import the settings (select "Resharper/Options", Languages/Common/Code Style Sharing, Import button).

However, the first solution has the advantage that ReSharper will pick up any changes that might be made to the shared settings file.