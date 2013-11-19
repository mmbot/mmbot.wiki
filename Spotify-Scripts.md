The Spotify scripts currently have an issue as the native assemblies cause scriptcs some strife.

The best thing is to get the assemblies from the referenced packages and place them in the instance folder. They should then be picked up correctly. Have them resolved only from the packages folders seems to cause issues for the scriptcs runner.