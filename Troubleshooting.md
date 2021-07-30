## Troubleshooting the install

We have noticed that the octis package creates issues on some machines. Here is a workaround if this happens to you, which relies on the use of Anaconda.

    wget https://repo.anaconda.com/archive/Anaconda3-2021.05-Linux-x86_64.sh
    chmod +x Anaconda3-2021.05-Linux-x86_64.sh
    ./Anaconda3-2021.05-Linux-x86_64.sh

Log out of your terminal and log back in.

    conda update conda
    conda create --name PeARS python=3.6
    conda activate PeARS
    cd PeARS
    git clone https://github.com/PeARSearch/PeARS-fruit-fly.git
    pip install --upgrade pip
    pip install -r requirements.txt

