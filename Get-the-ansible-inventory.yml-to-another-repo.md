# header
The workflow [get-inventory.yml](https://github.teliacompany.net/telia/template-inventory/blob/main/.github/workflows/get-inventory.yml) shows how to get ansible-inventory.yml from telia/inventory-data-transformation.

Generate a PAT token: https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token
Selected scopes = repo

Insert the PAT token as Action secret in the repository where the workflow to get the inventory are.
Settings -> Secrets -> Actions -> New repository secret 
# header
text
