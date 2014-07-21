# Welcome to the Scholarship Application App wiki!


## Toubleshooting

If you run into the `No input file specified` error, then it's likely an issue with the path declarations in the **Homestead.yml** file.

Double check your file paths in the `sites:` section to make sure they are correct. 

Also, if you make any edits to the **Homestead.yml** file and have already run `vagrant up`, then you'll need run the following command:

	$ vagrant provision
	
This will update the virtual machine's setup and make sure it picks up the changes to the **Homestead.yml** file.
