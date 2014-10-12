This document will show you how to use slingshot to create, deploy and run primogeni network experiments. It will also show you how to visualize the results and inspect the state of the network during the experiment. To do that, we will use a simple network model as an example. In particular, we will use the following dumbbell network, which contains two subnetworks, each with 4 hosts and one router:

<img src="https://github.com/netsym/primogeni/blob/master/doc/images/example_model.png" alt="dumbbell topo" style="width:3in">

##Creating Network Model

In PrimoGENI, one can write a network model in Python, Java, or XML. The latter is normally used by some network topology generator tools and is therefore not meant for editing directly by the experimenter. In the following, we first start with using Java and then move to use Python to develop the same network model.

###The First Java Model

All Java models must extend `jprime::util::ModelInterface` which contains one abstract function, `buildModel()`, which the user is expected to overwrite. Within the `buildModel` function you are able construct the model for the specific experiment. In this example, we will be constructing the simple dumbbell network shown above.

First, we need to create and edit a java model file, [MyFirstJavaModel.java](https://github.com/netsym/primogeni/blob/master/examples/MyFirstJavaModel.java) (which can be located at the primogeni/examples directory). You can edit your java file in slingshot directly. We start with some content that looks this:
<pre>
  import java.util.ArrayList;
  import java.util.Map;
  import jprime.Experiment;
  import jprime.Interface.IInterface;
  import jprime.Link.ILink;
  import jprime.Net.INet;
  import jprime.Host.IHost;
  import jprime.Router.IRouter;
  import jprime.database.Database;
  import jprime.util.ModelInterface;

  public class MyFirstJavaModel extends ModelInterface {
      public MyFirstJavaModel(Database db, Experiment exp) {
          super(db, exp, new ArrayList<ModelParam>());
      }
      public INet buildModel(Map<String, ModelParamValue> parameters) {
          return null;
      }
  }
</pre>

Next we rewrite the `buildModel()` method to create the model. We build the model from top to bottom. First, we use `exp` to create a top-level network, which we name as `top`. `exp` is provided by 
`ModelInterface` to represent an experiment to be build. We're expected to create a top-level network for the experiment using `createTopNet()`, which takes the name of the top-level network as its argument. Next, we create a subnetwork, called `left`, within the top-level network. We use the `createNet()` method, which takes the name of the subnetwork as its argument. 
<pre>
  ...
  public INet buildModel() {
      INet topnet  = exp.createTopNet("top");
      INet left_net = topnet.createNet("left");
      return topnet;
  }
  ...
</pre>

Next we create the four hosts and one router in the left subnetwork. Each of the four hosts has a single interface. The router has four interfaces. We then connect the hosts to the router by creating a link between a host’s interface and one of the router’s interface.
<pre>
  IHost h1 = left_net.createHost("h1");
  IInterface if1 = h1.createInterface("if0");

  IHost h2 = left_net.createHost("h2");
  IInterface if2 = h2.createInterface("if0");

  IHost h3 = left_net.createHost("h3");
  IInterface if3 = h3.createInterface("if0");

  IHost h4 = left_net.createHost("h4");
  IInterface if4 = h4.createInterface("if0");

  IRouter r = left_net.createRouter("r");

  ILink l1 = left_net.createLink();
  l1.attachInterface(if1);
  l1.attachInterface(r.createInterface("if1"));

  ILink l2 = left_net.createLink();
  l2.attachInterface(if2);
  l2.attachInterface(r.createInterface("if2"));

  ILink l3 = left_net.createLink();
  l3.attachInterface(if3);
  l3.attachInterface(r.createInterface("if3"));

  ILink l4 = left_net.createLink();
  l4.attachInterface(if4);
  l4.attachInterface(r.createInterface("if4"));
</pre>

Since the other subnetwork (on the right) is identical to the left network, we can simply copy it:
<pre>
  INet right_net = (INet)left_net.copy("right", topnet);
</pre>

The first argument of the `copy()` method is the name of the subnetwork to be created, and the second argument is parent network, where the new subnetwork is attached to. Note that the  `copy()` method does a deep copy of all sub-elements. That is, the four hosts, the router, the interfaces and the links are all copied.  PrimoGENI uses a memory efficient copying method, called model replication, which is designed for building large models. It can result in significant memory savings.

Next, we connect the left and right subnetworks together by creating a link between the two routers:
<pre>
  ILink toplink = topnet.createLink("toplink");
  toplink.attachInterface(((IRouter)left_net.get("r")).createInterface("if0"));
  toplink.attachInterface(((IRouter)right_net.get("r")).createInterface("if0"));
</pre>
The `get()` method allows you to retrieve child nodes using their names.

By now, we have finished the `MyFirstJavaModel.java` model. Note that in this example, we do not set any properties  (such as link delay and bandwidth); the model uses the default. You can use the setter and getter methods for all model properties. You can take a look at the Java API for details on how to do this. For simplicity, we will defer this until we load the model into slingshot.


###The Second Java Model: Adding Routing & Traffic

Our first model only consists of a network topology. It's missing some critical elements, in particular, network traffic and routing information. In this section, we are going to extend the first model and add traffic and routing. The model will be stored in [MySecondJavaModel.java](https://github.com/netsym/primogeni/blob/master/examples/MySecondJavaModel.java).

For traffic to flow on a network, the routers and hosts need to know how to forward the packets. The primex simulator, on which we build primogeni, allows the user to specify static routing. Static routing means that all routes are calculated before the model is executed (i.e., during model compilation). In particular, the static routing scheme implemented in primex is called [spherical routing](https://www.primessf.net/bin/view/Public/PublicationsSphericalRouting), where static routes are calculated in units of routing spheres (a sphere is simply a network controlled by the same routing decision). It means the user can simply specify the routing policy to be used for each network. If a network does not specify a routing policy, the default is to use the parent's routing policy. 

Currently the simulator supports three routing policies: shortest-path, simple BGP (policy-based valley-free shortest path), and algorithmic routing. For the sake of simplicity we will use shortest-path routing in this example. To add shortest-path routing for the model, we can simply create one for the top-level network:
<pre>
  topnet.createShortestPath();
</pre>

Of course, we can create separate routing policies for different subnetworks. For example, we can add another shortest-path routing to the left subnetwork:
<pre>
  left_net.createShortestPath();
</pre>

In general, we recommend adding separate routing to each subnetwork. It can significantly reduce the size of the routing information needed when running the model. This is important when you design large network models.

Next, we will place traffic on the network. The simulator comes with some common traffic types, including:
* Ping traffic (for sending ICMP pings)
* TCP traffic (for downloading data from server to client with TCP)
* UDP traffic (for downloading data from server to client with UDP with constant bit-rate)

Model developers can also add new types of traffic/applications with relative ease. In this example, we'll simply direct two flows. We have the host `h1` in the left subnetwork to download a 10 MB file from the host `h2` in the right subnetwork at 10 seconds into the simulation; we also have the host `h2` in the left subnetwork to download a 10 MB file from the same host `h1` in the right subnetwork at 13 seconds:
<pre>
  IHost left_h1 = (IHost)left_net.get("h1");
  IHost left_h2 = (IHost)left_net.get("h2");
  IHost right_h2 = (IHost)right_net.get("h2");
  TrafficFactory trafficFactory = new TrafficFactory(topnet);
  trafficFactory.createSimulatedTCP(10, 100000000, left_h1, right_h2);
  trafficFactory.createSimulatedTCP(13, 100000000, left_h2, right_h2);
</pre>

The `TrafficFactory` class provides methods to simply add TCP, UDP and Ping traffic flows. We need to specify a reference to the model node where we want to add the traffic specification when we create a new object of `TrafficFactory`. This needs to be a network that contains both the client node and the server node (in this case, it’s topnet). In the `createSimulatedTCP()` method, the first argument is the time at which this traffic action will become active. The second argument is the number of bytes to be downloaded from the server to the client. The third argument is the client node and the last argument is the server node.


###The Third Java Model: Adding Emulation

The two previous models contain purely simulated elements. PrimoGENI supports both simulation and emulation. In this example, we are going to add some emulation capabilities. The model for this example is built on the previous model and stored in [MyThirdJavaModel.java](https://github.com/netsym/primogeni/blob/master/examples/MyThirdJavaModel.java).

An emulated host or router differs from a simulated one in that it can run real applications and protocols on a real machine. Packets generated by the real applications and protocols running on the real node (which may be a virtual machine with a full-fledged operating system) will be intercepted by PrimoGENI and redirected to the network simulator, where they will be added with delays and may get dropped in some cases, according to the simulated network conditions.

PrimoGENI supports two emulation modes (both for running real applications and protocols): remote and collocated. Remote emulation means that the real applications are run on a machine different from the machine running the simulator. Collocated emulation means that the simulator and real applications and protocols are run on the same machine, although in different virtual machines.

In the third example, we use the collocated emulation mode. We use the same dumbbell model, but designate host `h3` both in the left and right subnetworks as emulated. That is, PrimoGENI will create two virtual machines for the two hosts in the model. To do that, we simply mark the hosts to be emulated using the `enableEmulation()` method:
<pre>
  IHost h3 = left_net.createHost("h3");
  h3.enableEmulation();
</pre>

Then, as before we make a copy the network so that we have two subnetworks each with an emulated host:
<pre>
  //create the right network
  INet right_net = (INet)left_net.copy("right_net",topnet);
</pre>

Note that it is required that `enableEmulation()` be called on a host or router after all its interfaces have been created.

Once we create the model, we want to create TCP flows using `iperf`. Specifically, we will start an iperf server on host `h3` in the right subnetwork and an iperf client on host `h3` in the left subnetwork, so that traffic is flowing from right to left:
<pre>
  //add emulated traffic
  IHost right_h3 = (IHost)right_net.get("h3");
  trafficFactory.createEmulatedTCP(5, 100000000, right_h3, h3);
</pre>

The `createEmulatedTCP()` method will start an iperf flow between `right_h3` and `h3`. Although this is a powerful way to start traffic between entities outside the control of our simulator, the availability of these types of commands is limited. Consequently, if the user desires to run any application on the virtual machines that correspond to `h3` and `right_h3`, he can log onto the corresponding virtual machine and run the application directly on the virtual machine. 


###Creating your First Python Model

You can also create models in Python. The following code shows the python code that generates the same model as the first Java model we created earlier. 
<pre>
  topnet = exp.createTopNet("top")
		
  left_net = topnet.createNet("left")

  h1 = left_net.createHost("h1")
  if1 = h1.createInterface("if0")

  h2 = left_net.createHost("h2")
  if2 = h2.createInterface("if0")

  h3 = left_net.createHost("h3")
  if3 = h3.createInterface("if0")

  h4 = left_net.createHost("h4")
  if4 = h4.createInterface("if0")

  r = left_net.createRouter("r")
  
  l1 = left_net.createLink()
  l1.attachInterface(if1)
  l1.attachInterface(r.createInterface("if1"))
  
  l2 = left_net.createLink()
  l2.attachInterface(if2)
  l2.attachInterface(r.createInterface("if2"))
  
  l3 = left_net.createLink()
  l3.attachInterface(if3)
  l3.attachInterface(r.createInterface("if3"))
  
  l4 = left_net.createLink()
  l4.attachInterface(if4)
  l4.attachInterface(r.createInterface("if4"))
  		
  right_net = left_net.copy("right",topnet)
  
  toplink = topnet.createLink("toplink")
  toplink.attachInterface(left_net.get("r").createInterface("if0"))
  toplink.attachInterface(right_net.get("r").createInterface("if0"))
</pre>

In the primogeni [examples directory](https://github.com/netsym/primogeni/blob/master/examples), you should be able to find the python models that correspond to the three Java models described earlier.


##Managing Experiments with Slingshot

In this section we are going to briefly go over some important aspects of managing experiments in slingshot. In general, there are six steps to executing a experiment:
  1. Create an experiment with a new model or from an existing model from database.
  2. Modify specific network configurations of the model interactively. 
  3. Compile the model so that the experiment can be launched properly.
  4. Run the experiment on a given runtime environment.
  5. Monitor the experiment execution and collect results for postmortem analysis.

###Creating an Experiment

When you first enter slingshot, you'll be presented with the `Project View`, as shown below.

<img src="https://github.com/netsym/primogeni/blob/master/doc/images/slingshot_projectview.png" alt="prjview" style="width:7in">

`Project` (see circle 1) indicates that currently slingshot is in the "Project View". The `Project View` contains a `Project Explorer` (see circle 2) on the left, which may contain one or more folders, including a folder named `Models`, which is expected to store network models generated by slingshot's own topology generators or imported from other model generators. Each created experiment will also be stored in a separate folder to store all data related to the experiment, including arbitrary user files and the experiment results. An experiment can also be "saved" in the folder; one can "reopen" an experiment by simply double-clicking on the corresponding experiment folder.

You can directly edit model files in slingshot (like in Eclipse). There will be an editor window for each open file. Slingshot's built-in editor can edit xml, java, and python files with minimal syntax highlighting. 

To create a new experiment, you can either select from the menu `File > New > Experiment`, or by clicking on the button next to the disk icon (see circle 3). You will then be prompted with a dialog asking for the name of the new experiment and the name of the model file to start with. 

<img src="https://github.com/netsym/primogeni/blob/master/doc/images/slingshot_new_exp_dialog.png" alt="newexp" style="width:5in">

In this example, we use "MyFirstJavaModel" as the `Experiment Name` and select the file `MyFirstJavaModel.java` located at `primogeni/experiments` directory for the `Model file`. After you click `Finish`, a new experiment will be created with a new folder with the name "MyFirstJavaModel". After the experiment has been created, slingshot will change to the "Model View" (see circle 1) shown below:

<img src="https://github.com/netsym/primogeni/blob/master/doc/images/slingshot_projectview.png" alt="prjview" style="width:7in">

Here are the major elements displayed:
  1. **Views:** Slingshot has a `Model` View and a `Project` View; we're current in the Model View.
  2. **Network Graph:** The topology of the network model is displayed as an interactive graph. Different node types have different shapes (for example, a host is shown as a rectangle and a router is shown as a circle). 
  3. **Attribute TreeList:** The attribute tree-list allows you to explore the detailed configuration of each model node (i.e., network component), such as assigned IP address of a network interface within a host, or a link's bandwidth. When the experiment is being executed, the values under `runtime state` will be updated in real time, so you can monitor the network transactions.
  4. **Jython Console:** In the console you are able to inspect and modify the network model using Python. One can use the console to make changes to the network programmably.
  5. **Log:** Informational, warning, and error messages will be displayed here. 
  6. **Basic Controls:** The left icon is to save the current experiment and the right icon is to create a new experiment. The icons are put here for convenience; they all have corresponding menu selections.
  7. **Experiment Controls:** The left icon compiles the model to prepare it to run. (Note that after a model is compiled it cannot be modified). The middle icon executes the experiment after compilation. The right icon terminates the running experiment.
  8. **Asynchronous Controls:** These controls allow you to attached and detach slingshot from an active experiment. (Currently these functions are experimental only and are disabled for the public version.)
  9. **Create/Edit Runtime Environment:** The button is used to create a new environment, or to edit or delete an existing environment. A runtime environment contains all necessary information of the platform on which slingshot can launch experiments.
  10. **Visualization Controls:** The first icon redraws the network graph (shown by circle 2); the second button pauses the real-time update of the network graph (to save CPU time); the third button adds a graph overlay (which is expected to draw on the network graph to show important information, such as the path found by traceroute); and the last button clears out the graph overlays. 
  11. **Experiment Controls:** The left icon compiles the model. The middle icon executes the experiment. The right icon plots the runtime state of the currently selected node in real time.
  12. **Console Controls:** The left icon saves the Python commands typed in the Jython Console and the right icon allows one to load a set of commands stored in a file to the Jython Console.
  13. **View Depth:** You can select the view depth of the network graph. The network graph can agglomerate the network elements in subnetworks to avoid clutter. With a smaller the view depth, slingshot will present a higher level of the network hierarchy. For example, if you change the view depth from 3 to 2, you will only see the topnet and two subnetworks. The hosts and routers within the two sub networks will not be shown in the graph. 


###Modifying Network Configurations

Nearly all model elements, including hosts, router, network interfaces, and links have properties which can be changed by the user. We can either change the network configuration in the Attribute TreeList or through the Jython Console. 

Let's first select a host clicking the corresponding node in the Network Graph. In this case, let's suppose we select host `h3` in the right subnetwork. When a node is selected by the mouse, it is highlighted in red. 

<img src="https://github.com/netsym/primogeni/blob/master/doc/images/slingshot_edit.png" alt="prjview" style="width:7in">

You can reference the currently selected node in the Jython Console using the variable `sel`. For example, you can get the name of the selected network component (both relative name and the fully qualified name) as follows:
<pre>
  >>> sel.getName()
  u'h3'
  >>> sel.getUniqueName()
  top:right:h3
  >>> 
</pre>

You can get the reference to a child node using the `sel.get()` method with its name as the argument. For example, you can get the network interface of the currently selected node (a network interface is a child node of host). Once we have that, we can change the properties of the model node. In the following, we change the bit rate of the network interface to be 10 Mbps:
<pre>
  >>> if0 = sel.get("if0")
  >>> if0.setBitRate(1e8)
  >>> if0.getBitRate()
  1.0E8
  >>>
</pre>

You can simply do the same on the Attribute TreeList, which shows all the properties associated with the currently selected node. If the attribute can be modified, you can double click on the attribute entry and then enter the new value directly. Although they both achieve the same function, the Jython Console provides a programmable interface to the model configuration and therefore is more powerful than the Attribute TreeList. In the following, we use the Jython Console to create two more subnetworks (which are exact copies of the existing two) and link them together with the existing subnetworks:
<pre>
  >>> left_net = topnet.get("left")
  >>> n1 = left_net.copy("third", topnet)
  >>> n2 = left_net.copy("fourth", topnet)
  >>> toplink = topnet.get("toplink")
  >>> toplink.attachInterface(n1.get("r.if0"))
  >>> toplink.attachInterface(n2.get("r.if0"))
  >>>
</pre>

Here, `topnet` refers to the top-level network. First, we get a reference to the left subnetwork using the `get()` method with the name of the subnetwork "left". We then create two copies of the same subnetwork. Next we get a reference to the link connecting the left and right subnetworks, which is named as `toplink`.  We attach two more interfaces to the link; that is, we create a switch with multiple ports that connect to the interface `if0` of the router `r` of all four subnetworks. You can visualize the modified network by clicking `Start Visualization` button (marked by a red circle in the graph below). The resulting topology consists of four sub-networks.

<img src="https://github.com/netsym/primogeni/blob/master/doc/images/slingshot_modify.png" alt="prjview" style="width:7in">


###Compiling the Experiment

Once the model has been created and configured properly. It's time to compile the experiment. This step includes:
  * assigning unique ids to all network components
  * assigning ip and mac addresses to network interfaces
  * pre-calculating static routing information
  * partitioning the model if for parallel network simulation
  * preparing for the information necessary for the compute nodes to launch the experiment

Although this step involves quite some work, from the user's point of view it's quite straightforward. All you'd need to do is click the `Compile` button in the `Model View`, or select from the menu: `Experiment > Compile Experiment`. Slingshot will prompt with a dialog asking for the prefix for IP assignment for all network interfaces defined in the model. You can use the default `192.1.0.0/16` and click the `Finish` button. Once an experiment is compiled, you cannot make structural modifications to the model, such as adding a host, interface or link. You can still change the properties of the model, such as changing the link bandwidth.


###Running the Experiment

Before running a experiment, one needs to specify the runtime environment to launch the experiment. Please refer to the [Installation Guide](https://github.com/netsym/primogeni/wiki/Installation-Guide#prepare-runtime-environments) for detailed instructions on how to prepare runtime environments for slingshot.

###Experiment on Local Machine

We are going to use
[MySecondJavaModel.java](https://github.com/netsym/primogeni/blob/master/examples/MySecondJavaModel.java)
as an example to show how to run an experiment on the local
machine. PrimoGENI currently only support simulation experiments on
the local machine. In particular, one cannot instantiate emulated
hosts.  To run the experiment we first create and compile
MySecondJavaModel experiment using `MySecondJavaModel.java` as the
`Model file`. We then execute the experiment by clicking the `Launch`
button in the `Model View`, or by selecting from the menu: `Experiment
> Launch Experiment`. Slingshot will prompt you with a dialog asking
for the runtime environment as seen here:

<img src="https://github.com/netsym/primogeni/blob/master/doc/images/slingshot_modify.png" alt="prjview" style="width:5in">

Here we select `Local Simulation` and click the `Next` button. Now all we need to do before executing the model
is to configure the local environment as seen here:

<img src="https://github.com/netsym/primogeni/blob/master/doc/images/slingshot_localsim_2.png" alt="prjview" style="width:5in">

We need to specify three parameters:
  1. `Runtime`: How many seconds do you want to run the experiment?
  2. `Number of Processors`. How many processors do you want to use to run the simulator?
  3. `Pace Simulation Speed`: How do you want to run the simulation with respect to the wall-clock time? Because simulation can execute much faster (or slower) than real-time, we may want to slow it down to keep it in pace with the real time. If we use 0, the simulator will run as fast as possible. If we use 0.5, the simulator will run half as fast as the wall-clock time if possible. And if we use 1, the simulator will try to run in sync with the wall-clock time.

Now, we click `Finish` and the experiment will start. If everything is as expected, the color of the nodes will change in response to the their traffic intensity, as shown here:

<img src="https://github.com/netsym/primogeni/blob/master/doc/images/slingshot_localsim_3.png" alt="prjview" style="width:7in">

The warmer the color the higher the intensity. While the model is executing, you can choose one of the nodes which has through traffic and click on the `Live Graph` icon (indicated by the red circle above). You should be able to see something like this:

<img src="https://github.com/netsym/primogeni/blob/master/doc/images/slingshot_localsim_4.png" alt="prjview" style="width:7in">

Note that as the experiment is executed, the simulator can export state changes to Slingshot for visualization, which includes node color changes in the Network Graph and also the values listed in the `runtime state` in the Attribute TreeList. For computationally intensive models, this overhead can be substantial; as such PrimoGENI may choose to to disable it. 
	

####Experiment on a GENI Slice

Suppose that you have already set up a runtime environment for a
pre-allocated GENI slice (see
[here](https://github.com/netsym/primogeni/wiki/Installation-Guide#prepare-runtime-environments)
for instructions of how to do so). Now we are going to use
[MyThirdJavaModel.java](https://github.com/netsym/primogeni/blob/master/examples/MyThirdJavaModel.java)
as an example to show how to run an experiment on the GENI slice
specified by the runtime environment.

We first create and compile the experiment, then execute the
experiment by clicking the `Launch` button in the `Model View`, or by
selecting from the menu: `Experiment > Launch Experiment`. Slingshot
will prompt you with a dialog asking for the runtime
environment. Select the runtime environment for the GENI slice you
prepared earlier and click `Next`. Enter the runtime you'd like to run
your experiments (say, 1000 seconds) and then click `Finish`.
 
Slingshot will then start communicating with the slice to deploy the
experiment. This may take a few minutes. You will be notified once the
experiment is ready run. You will see a dialog like this:

<img src="https://github.com/netsym/primogeni/blob/master/doc/images/slingshot_pg_5.png" alt="prjview" style="width:4in">

Click `OK`. When the experiment is run, you will be able to see the
`Time` field (located below the `Attributed TreeList`) starts
ticking. As traffic flows, you will see the the color of the nodes
changes in response to the traffic intensity.

One can reuse the runtime environment as long as the slice is still
active. You can remove the runtime environment by selecting
`Experiment > Create/Edit Environments`, select the environment and
click the `delete` button. A dialog box will appear; if you confirm,
the chosen environment will be removed. Note that removing a runtime
environment does not imply that the corresponding GENI slice is
reclaimed. You need to explicitly delete the slice at the GENI portal
or wait for the slice to expire.
