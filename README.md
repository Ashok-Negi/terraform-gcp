                                                                                                                  # terraform-gcp


# I am using this reopo to demonstrate the GCP services using terraform


#1. How to install Terraform on your linux machine

    https://developer.hashicorp.com/terraform/install#linux


    wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg

      This downloads the Hashicorp GPG key, and sends it to the standard output and then using PIPE, downloads the key to "/usr/share/keyrings/hashicorp-archive-keyring.gpg"
      gpg --dearmor converts the ASCII-armored GPG key into binary format
      This file will be later used to verify packages from HashiCorp's repo
      Purposr: Ensures that the hashicorp repo you add is trusted and hasn't been tempered with.
      
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(grep -oP '(?<=UBUNTU_CODENAME=).*' /etc/os-release || lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
      
      Detects system arch
      Ensured APT uses the stored GPG Key
      Base Url of Hashicorp's package repo
      Gets UBUNTU Code name
      First tries /etc/os-release, falls back to lsb_release -cs 
      rites the repo definition into /etc/apt/sources.list.d/hashicorp.list.

      Output: deb [arch=amd64 signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com noble main

      
    sudo apt update && sudo apt install terraform

      Refreshes the package indexincluding the new HashiCorp repo), and 
      Installs Terraform from that repo

    Verify installation with

      terraform -v

      Output: Terraform v1.13.1
              on linux_amd64
