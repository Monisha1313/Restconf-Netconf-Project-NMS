# NETCONF and RESTCONF Demo with Spring Boot

A small Java project that shows two ways of managing network devices programmatically:

- **NETCONF**: a Java client that sends XML RPC messages over SSH to a NETCONF server.
- **RESTCONF**: a Spring Boot application that exposes RESTCONF-style HTTP endpoints using JSON, with data names based on IETF YANG models.

The RESTCONF side serves sample data held in memory. It does not configure a physical router or switch.
## Demo video


https://github.com/user-attachments/assets/9164095f-746e-4f11-afe1-9aec510840ab


## Documentation
[NMS_Project_Report_Monisha_S_R23EA103.pdf](https://github.com/user-attachments/files/36321181/NMS_Project_Report_Monisha_S_R23EA103.pdf)

## Tech stack

| Technology | Used for |
| --- | --- |
| Java 17+ | Application language |
| Spring Boot 4.1.1 | RESTCONF-style endpoints |
| Apache SSHD 2.10.0 | SSH connection for the NETCONF client |
| Maven (wrapper included) | Build and run |
| Docker (optional) | Running a NETCONF server (Netopeer2 and Sysrepo) |
| Postman (optional) | Testing the endpoints |

## Project structure

```
src/main/java/com/network/management/demo/
├── NetconfRestconfDemoApplication.java   Application entry point
├── DemoRunner.java                       Runs the client demo after startup
├── NetconfClient.java                    NETCONF over SSH
├── RestconfClient.java                   RESTCONF calls using RestTemplate
└── RestconfController.java               RESTCONF-style endpoints and sample data
nacm.json                                 Sample access control (NACM) settings, not loaded by the code
```

## Getting started

### Prerequisites

- JDK 17 or higher
- Docker, only for the NETCONF part

### 1. Clone the repository

```
git clone https://github.com/Monisha1313/Restconf-Netconf-Project-NMS.git
cd Restconf-Netconf-Project-NMS
```

### 2. Start a NETCONF server (optional)

```
docker run -it --name sysrepo -p 830:830 --rm sysrepo/sysrepo-netopeer2:latest
```

The demo connects to `localhost:830` with username `netconf` and password `netconf`. Without a server, the console shows `NETCONF failed` and the RESTCONF part still runs.

### 3. Run the application

Windows (PowerShell):

```
.\mvnw.cmd spring-boot:run
```

Linux or macOS:

```
./mvnw spring-boot:run
```

The application starts on `http://localhost:8080`. It then runs the NETCONF and RESTCONF demo and prints the results in the console.

Note: the startup demo updates the description of `GigabitEthernet0/1` to `Updated by NETCONF RESTCONF demo`.

## API endpoints

| Method | Path | Description |
| --- | --- | --- |
| GET | `/restconf/data/ietf-system:system` | Get system information |
| GET | `/restconf/data/ietf-interfaces:interfaces` | List all interfaces |
| POST | `/restconf/data/ietf-interfaces:interfaces` | Create an interface |
| PUT | `/restconf/data/ietf-interfaces:interfaces/interface?name={name}` | Create or replace an interface |
| GET | `/restconf/streams/NETCONF` | Server-sent event stream |

For `POST` and `PUT`, set the header `Content-Type: application/yang-data+json`. The server does not require authentication.

### Example request body

```json
{
  "ietf-interfaces:interface": {
    "name": "Loopback1",
    "description": "Created from Postman",
    "type": "iana-if-type:softwareLoopback",
    "enabled": true
  }
}
```

## NETCONF operations

| Operation in the console | What it sends |
| --- | --- |
| GET | `<get>` for the server's NETCONF capabilities |
| SET | `<edit-config>` on the NACM `write-default` setting |
| WALK | `<get>` for the whole `netconf-state` tree |
| NOTIFICATION | `<create-subscription>` |

The server may reject the `edit-config` request if the user does not have permission to change access control settings.

## Limitations

- Data is stored in memory and resets when the application restarts.
- There is no `PATCH` or `DELETE` support.
- There is no authentication or input validation.
- The event stream sends only a connection message.
- This is a learning demo, not a full implementation of the RESTCONF standard.
