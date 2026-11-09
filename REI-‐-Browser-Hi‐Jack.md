### Rapid Windows Endpoint Investigations - Browser Hi-Jack Collection

We recently encountered a "browser hi-jack" compromise in which the threat actor copied the entire browser User profile to an alternate path, then executed the browser with this new profile in an attempt to replicate authenticated sessions. 

Because the alternate path is non-standard, the default collector missed the new profile.

**NOTE**: 
Searching alternate paths and acquiring additional full profile is SLOW and potentially LARGE! I tend to execute the original Collector then check the MFT File Listing for indications of profile copy, then if warranted, run this alternate collector. 

If you are not concerned about time/collection size, you can of course incorporate this Artifact/YAML into the overall RTW Collector. 

**IMPORTANT**: 
This searches for "Local State" subdirectory to identify a "Profile" and looks for  "User Data" directory within that path. If either of these are NOT met, the artifact will not be acquired. 

Alternatively, as above, you may need to review MFT File Listing, then adjust the artifact YAML to reflect your specific use case. 

[Custom Windows Browser User-Data Artifact](https://github.com/secure-cake/rapid-endpoint-investigations/blob/main/Custom-Windows-Browser-UserData.yaml)

