****Introduction:****
The part of Svea recruitment process is to solve the small coding test, to check the coding
skills of candidate and what it would be work with candidate in future.
**1.	Requirements**
The task was to redesign the application considering following aspects for future, as application might grow when new features add in the current project.
•	Testability
•	Dependencies
•	Separation of responsibilities
•	Readability
•	Maintainability

**2.	System Requirements**

Below are the system requirements for this task
Android Studio version :	Android Studio 3.5.1
SDK version :	**Android 10.0 (Q)**
Kotlin version :	**1.3.50**
Target SDK API :	**29**
Minimum SDK API : 	**15**

****Dependencies****

To complete the task following libraries, API and Android architecture components are used.

**1. RecyclerviewAPI**

To show list of items is a common feature in most of the applications i.e. weather, news, YouTube etc. Android solve this by recyclerview which is designed to be efficient for
extreme large list. It allows to display simple textview to very complex views with
customization. In this task places list on first fragment has been created using
recyclerview with custom adapter containing place field. Recyclerview
make scrolling very efficient by reusing the views which goes off the screen, while developer don’t have to manage these issues. Other options to show country list are lists and gridview, but those are for small list lack flexibility and performance. In general, increased performance and flexibility make recyclerview better option for this task.


**2. Navigation Component**

To move between screen and pass the data, new navigation component of android architecture is used in this application. It follows the approach of one activity and multiple fragments hosting in navigation host controller. It handles user application journey and removes the complexity for moving data between screen by argument passing. It also handles the back and up actions and manages the backstack. This application has one activity and two fragments, first fragment shows the places and then pass the data using argument passing feature of to second fragment, when user click on any place in list, second fragment shows the detail depending upon the place.

**3. LiveData**

LiveData is part of lifecycle framework, which is basically an observable that emit data and observers object receives that and act according to logic. LiveData is lifecycle aware component and aware of the lifecycle of component attached to it. It manages the memory leaks and configuration changes and always provide the up to date data. This application also used the live data components to update the data of place list from viewModel to views and error if there is something wrong and loading if data is loading.

**4. MVVM**

MVVM is architecture pattern and it provide separation of components that provide different functionality. It also provides us a way to test our application in separation from android echo system. It provides separation between android business logic and android specific logic and allow us to write unit test more easily to test the business logic in viewModel, which is separate from the view. The view only handles the interface (activities and fragments) and not aware of then data sources. While model handles and manages the data from endpoints or from the database. This application also uses this approach where views are handled separately from model and viewModel. All the logic related to place items are handled in ListViewModel class while views are handles in fragments using recyclerview.

**Implementation**

The task is consisting of two screens (both fragment), build using navigation component. Mainactivity is hosting these fragments. First screen shows the places list, which is created using retrofit by fetching data from REST API and upon user click, pass that to second screen using navigation arguments. Based of response received viewModel create place list using business logic and update the first screen accordingly using LiveData.

**Future Development** 

There are number of improvements that can be implemented in this project. Such as

•	Dependency Injection (using dagger 2)
•	Unit testing (Mockito Library)
•	Image handling (Glide or Picasso Library)
•	Places location (Google Map)

**Remote Repository**
https://github.com/abidkhan135/svea_assignment

  

