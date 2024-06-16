GitHub Documentation
Project Overview

This project provides a Python implementation of a Time-based One-Time Password (TOTP) generator, leveraging the pyotp library. The implementation includes the capability to generate and verify TOTPs using different HMAC algorithms (SHA1, SHA256, SHA512).

Features

Generate TOTP based on a given key and timestamp
Support for multiple HMAC algorithms
Conversion of hex-encoded keys to base32 encoding
Prerequisites
Python 3.7 or higher
pyotp library
Installation
Clone the repository:

sh
Copy code
git clone https://github.com/yourusername/totp-generator.git
cd totp-generator
Install the required Python packages:

sh
Copy code
pip install pyotp
Usage
Run the script using:

sh
Copy code
python totp_generator.py
UML Diagrams
Class Diagram

plantuml
Copy code
@startuml
class TOTP {
  + generate_totp(key: str, time: str, return_digits: str, crypto: str) : str
  + main() : void
  - hex_to_base32(hex_key: str) : str
}

TOTP --> pyotp.TOTP
@enduml
Sequence Diagram

plantuml
Copy code
@startuml
actor User
participant "TOTP" as T
participant "pyotp.TOTP" as P

User -> T : run main()
T -> T : generate_totp(seed, steps, '8', 'HmacSHA1')
T -> T : hex_to_base32(seed)
T -> P : TOTP(base32_key, digits=8, digest=sha1)
P -> P : at(time_int)
T <- P : otp
User <- T : display TOTP
@enduml
Use Case Diagram

plantuml
Copy code
@startuml
actor User

rectangle "TOTP Generator" {
  usecase "Generate TOTP" as UC1
  usecase "Convert Hex to Base32" as UC2
  usecase "Support Multiple Algorithms" as UC3
}

User -> UC1
UC1 --> UC2
UC1 --> UC3
@enduml
Deployment Diagram

plantuml
Copy code
@startuml
node "User Device" {
  [Python Script]
}

node "Python Environment" {
  [pyotp Library]
}

node "GitHub Repository" {
  [Source Code]
}

"Python Script" --> "pyotp Library"
"Python Script" --> "Source Code"
@enduml
Code Documentation
TOTP Class

generate_totp(key: str, time: str, return_digits: str, crypto: str) -> str:
Converts the provided hex key to base32, initializes a pyotp.TOTP object, and generates a TOTP for the specified time.
main():
Sets up different seed values and test times, and prints TOTP values using different HMAC algorithms.
hex_to_base32(hex_key: str) -> str:
Converts a hex-encoded key to a base32-encoded key.
Example Output
sql
Copy code
+---------------+-----------------------+------------------+--------+--------+
|  Time(sec)    |   Time (UTC format)   | Value of T(Hex)  |  TOTP  | Mode   |
+---------------+-----------------------+------------------+--------+--------+
|  59           |  1970-01-01 00:00:59  | 0000000000000001 | 94287082 | SHA1   |
|  59           |  1970-01-01 00:00:59  | 0000000000000001 | 46119246 | SHA256 |
|  59           |  1970-01-01 00:00:59  | 0000000000000001 | 90693936 | SHA512 |
...
+---------------+-----------------------+------------------+--------+--------+
Contributing
Fork the repository
Create a new branch (git checkout -b feature-branch)
Commit your changes (git commit -am 'Add new feature')
Push to the branch (git push origin feature-branch)
Create a new Pull Request
License
This project is licensed under the MIT License.

Diagrams Explanation
Class Diagram: Illustrates the TOTP class and its relationship with pyotp.TOTP.
Sequence Diagram: Shows the interaction between the user, TOTP class, and pyotp.TOTP class during TOTP generation.
Use Case Diagram: Displays the primary use cases for the TOTP generator.
Deployment Diagram: Depicts the deployment of the Python script, the pyotp library, and the source code repository.
This documentation and the associated UML diagrams provide a clear and structured overview of the TOTP generator project, facilitating easier understanding and maintenance.