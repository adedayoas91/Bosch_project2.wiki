Welc# Bosch_project2

Project Objectives
    - Use Trello to map out processes
    - Spreadsheets for project planning
    - CI/CD

Steps to achieving task:
- Creating and pairing SSh keys with the Github repo and account
    run <ssh-keygen -t rsa>, copy the path the public key is saved in
        <cat ~/.ssh/id_rsa.pub>
  The generated ssh key should be copied and pasted into the Github account via (GitHub > Settings > SSH and GPG keys > New > Paste > Add) 
- Clone the repo with the SSH link 
  run <git clone <SSH-link> >
    Successful cloning should look as shown in the image below
<img width="1440" alt="Screenshot 2022-08-26 at 22 26 46" src="https://user-images.githubusercontent.com/47278559/187019584-aa92552f-0a16-4b5a-b6d6-5fa17804208a.png">

- After successfully cloning the repo, create a new virtual environment
  To create a new virtualenv; run <python3 -m venv ~/.<new name>>
                                    <source ~/.<new name>/bin/activate>

- Next install dependencies by running the Makefile with the command <make all>
<img width="1440" alt="Screenshot 2022-08-26 at 22 43 07" src="https://user-images.githubusercontent.com/47278559/187021746-dd21166d-d21d-403b-b1e0-8088928b4a40.png">

- Create a webapp using the command <az webapp up --name <webapp-name> --resource-group <resource-group-name> --runtime "PYTHON:<version>">
   In my own case, I have used webapp-name == "Briget"
                               resource-group-name == "Azuredevops"
                               version == 3.7
   The result can be seen as shown below
<img width="1440" alt="Screenshot 2022-08-27 at 02 09 00" src="https://user-images.githubusercontent.com/47278559/187021941-1fa901ec-c284-4e7f-ae9e-e59b0358e04d.png">


