## PasswordController

The PasswordController class is the main class of this gem, it has the following responsibilities:
- Identify the desired algorithm
- Provide methods to control the algorithms and related informations.

#### PasswordController Attributes/Propertys

This class consists in only one attribute/property:
- The instance of the desired algorithm

#### PasswordController Methods

- Initialize:

      The initialize method is responsible for identify and instantiate the desired algorithm controller.

- "is_password?" or "==":

      This method is for compare a given entry with the hash of some secret.

- Secret:

      The secret method return the created hash of the secret.

- Prepare for save:

      The .prepareForSave() method returns all necessary information for future comparisons. You must store all this informations for future comparisons.