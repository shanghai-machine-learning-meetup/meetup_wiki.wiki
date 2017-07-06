* How do I install dependencies / modules (ex. bcolz, etc) ?
  You have to write them in "floyd_requirements.txt". 
  See Documentation : http://docs.floydhub.com/home/installing_dependencies/

* I want to run the notebook in Python 2.7 / Theano/.
  By default Floydhub runs in Python 3. To change you have to select the proper environment.
  See Documentation : http://docs.floydhub.com/home/environments/

* Examples:

* Run floyd with python2 and tensorflow
  floyd run --env tensorflow-1.2:py2

* Run floyd with python2 and theano
  floyd run --env theano-0.9:py2

* How do I run a jupyter notebook on floyd
  See Documentation : http://docs.floydhub.com/guides/jupyter/
  floyd run --mode jupyter
  # you can cumulate with other options: floyd run --mode jupyter --env tensorflow-1.2:py2

* How do I install python packages on floyd:
  See Documentation : http://docs.floydhub.com/home/installing_dependencies/
  create a floyd_requirements.txt file and write down your dependances on that file:
  Example of floyd_requirements.txt content:
  	keras==1.2.2
	bcolz
	

* How do I restart when I stop ?
  You can't, you have to run everytime.
  (floyd stop <instance id> to stop your instance)

* Do I have to download data every time ?
  For big data sets, you can save them on Floydhub server.
  See Documentation : http://docs.floydhub.com/home/using_datasets/

* Here a summary of the steps:
floyd data init <path to the data you want to upload>
floyd data upload

floyd data status #lists all the data you updated, find your data and get its id

#then restart your floyd service
floyd run <your options> --data <your data id>

example: 
floyd run --mode jupyter --env tensorflow-1.2:py2 --data KXtFZ7eqrBFK5efRt5VPf2

you will then find the data in the /input directory of your floyd server