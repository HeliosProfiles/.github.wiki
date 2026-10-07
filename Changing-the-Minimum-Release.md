Sometimes, the minimum release level of a profile might need to be adjusted, for example if a change to a profile is reliant on capabilities in a new Helios level, or an updated JSON interface was needed.

1. Assumption is that you are using GitHub Desktop.
1. Edit the file `your-profile-directory\.github\workflows\BuildProfilePackage.yml`

   <img width="540" height="401" alt="image" src="https://github.com/user-attachments/assets/81b4c199-4645-43ff-8c75-ca64944e5cad" />

1.  around line 18, the following code appears
  ```
...

env:
  VEHICLE: CH-47F
  VEHICLECOMMONNAME: CH-47F
  MINHELIOSRELEASE: 1.6.6162.0000
  PROFILENAME: CH-47F_MadKreator37
  AUTHOR: MadKreator37

...
  ```
1. Change the value of `MINHELIOSRELEASE`
1. Commit and Push
1. The next automatic or manual package build using the CreateHelios16 Action Workflow will have the new minimum release.

[!WARNING] do not alter the indentation of the existing code in the YAML file. 
 

