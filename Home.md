# Xamarin Forms Architecture
## ANDROID/
### Renderers 
Platform specific renderers for controls Android.
### Services
Platform specific services for Android.

_Example: Providing access to the file system_
## UWP/
### Renderers 
Platform specific renderers for controls UWP.
### Services
Platform specific services for UWP.

_Example: Providing access to the file system_
## IOS/
### Renderers 
Platform specific renderers for controls iOS.
### Services
Platform specific services for iOS.

_Example: Providing access to the file system_
## XAMARIN FORMS/
### Behaviors
Behavior classes such as turning events into commands for binding.
### Controls
Custom made controls that’s ready to be used.

**Notes: When creating a control. Always try to avoid any platform specific code. Make it usable for binding.**
### Converters
Converters to be used for bindings.

_Example: Inverting a boolean value_
### Extensions
Different extensions on objects that lives inside the Xamarin Forms framework. Other extension methods should be implemented in the Core-library.

_Example: Layout extension or Application extension_
### Views
Apps pages and views. Xaml code.

**Notes: Always try to avoid putting code in the ”code behind” file. Always use the page view model.**
### Resources
Here are the language .resx files.
### Services
Services that lives inside the Xamarin Forms framework. Other services should be implemented in the Core-library.

_Example: Logger service or Permission service_

**Notes: If the service will be used outside the Xamarin Forms project it needs an interface in the Core-library.**
### Utils
-	Component container: Ioc-Container built on Unity. Containing service interface with the implementation.
-	View container: Containing a view model with the page.
### ViewModels
Apps view models.

**Notes: Page should always have a view model. The view model needs to derive from BaseViewModel and needs to be initialized in the bootstrapper.cs file for the ViewContainer.**
## CORE/

**Notes: Core is a library that’s standalone from Xamarin Forms. The code doesn’t know in what environment its being run. Try keeping as much code here and keep it unaware of Xamarin Forms or other platform specific logic.**
### Configs
-	App config: Configurations for the app
-	Service config: Configurations and service url:s for the services.
### Extensions
Different extensions on objects that could be accessed over all the projects.
### Interfaces
Interfaces that could be accessed over all the projects.

**Repositories**

Repository interfaces.

**Services**

Service interfaces.
### Models
Apps business objects.

**Dtos**

Data transfer objects when we call an API.

**Notes: When a call for an API is done and we have the dto, we convert it to a model that suits the app itself. Never try to modify this dto different from APIs same object.**
### Repositories
Logic to access the local storage such as SQLite.
-	DatabaseRepository: SQLite logic (Access through the Interface)
-	MemoryRepository: An akavache storage. Saving and reading objects in memory. Is alive throughout the apps lifecycle.
-	StorageRepository: An akavache storage. Saving and reading complex objects to disk. The difference from the SQLite repository is that this storage can save complex objects.
Services
Logic for all service based code. This should try to follow a “Single responsible pattern”. 

_Example: LoginService or CalculateServicePrice_

**1.	When creating a service, always try to keep in mind that it should be testable in a simple UnitTest.**

**2.	If a service is calling a backend service it should derive from the BaseService class. This is prepared with an HttpClient and MakeRequest method.**
### Validations
Logic that handles validations.

**Interfaces**

IValidationRule interface that has a “validation message” and a “Check” method.

**Models**

ValidatableOject that holds a value, rules and errors. 

**Rules**

Different rules that could be applied for a validatable object.

_Example: IsValidEmailRule or IsNotNullOrEmptyRule_
