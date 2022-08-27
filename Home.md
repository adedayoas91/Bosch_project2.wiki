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
  To create a new virtualenv; run <python3 -m venv ~/.<new name> >
                                    <source ~/.<new name>/bin/activate >

