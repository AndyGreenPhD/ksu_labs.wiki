# Terraform overview

Terraform is an "infrastructure as code" (IaC) tool developed by HashiCorp.  Terraform uses human-readable text-based configuration files to define and create both cloud and on-prem resources.  These configuration files can be created, viewed, and edited using a regular text editor.  You can learn more about Terraform by visiting [https://developer.hashicorp.com/terraform/intro](https://developer.hashicorp.com/terraform/intro)

Students must install the Terraform application on their local system as the first step.  Installation only has to be done once and does not need to be done on a per-lab basis.

Failure to properly install Terraform will result in students being unable to instantiate a cloud-based lab environment.

Installing Terraform is a fairly simple and straightforward process.  We will outline the steps below for Windows and Mac users.

## Installation steps

### Windows 

(tutorial video available at [this location](https://mediaspace.kennesaw.edu/media/Terraform+install+-+Windows/1_ppeuwni7))

1. Download the appropriate package for your system from the [Terraform downloads page](https://www.terraform.io/downloads.html).
2. Extract the downloaded archive to $HOME\terraform.
3. Open a command prompt and type _cd terraform_ to change your location into the directory you just created
4. Type _terraform version_ to verify that Terraform is installed
5. Open the Windows start menu and type "Environment Variables"
6. Choose "Edit the system environment variables".
7. Click on the "Environment Variables" button.
8. Modify the PATH variable to include the $HOME\terraform directory

### Mac

1. Use [Homebrew](https://brew.sh/) to install Terraform: brew install terraform
2. Open a terminal and type _terraform version_ to verify that Terraform is installed and in your system's PATH.
