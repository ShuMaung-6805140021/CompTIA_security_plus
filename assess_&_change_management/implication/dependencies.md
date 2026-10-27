- Dependencies are relationships in which one system, application, service, or component relies on another to function correctly.

- In CompTIA Security+, understanding dependencies is important before making IT changes because changing one component can affect other systems that depend on it.

1. Simple example

- Imagine a company has a website that depends on a database server to store customer information.
- The website depends on the database server.
- If the database server stops working, the website might still open, but features such as viewing customer records or placing orders may fail.
- Key idea: A change or failure in one component can affect another component that depends on it.

2. Common examples of dependencies

| Component          | Depends on           | What happens if the dependency fails?                            |
| ------------------ | -------------------- | ---------------------------------------------------------------- |
| Website            | Database server      | Customer data may become unavailable.                            |
| Web application    | DNS service          | Users may be unable to reach the application by its domain name. |
| Employee computers | DHCP server          | Devices may fail to obtain IP addresses automatically.           |
| Email service      | DNS and mail servers | Email delivery or access may fail.                               |
| Application        | Operating system     | The application may stop working if the OS is incompatible.      |
| Network service    | Router               | Devices may lose connectivity to other networks.                 |

3. Why are dependencies important when making changes?

- Suppose an administrator wants to upgrade a database server.
- 1.The administrator identifies applications that use the database.
- 2.The administrator checks whether the upgrade will affect those applications.
- 3.The administrator schedules a maintenance window if needed.
- 4.The administrator backs up the database and tests the upgrade.
- 5.The administrator verifies that dependent applications work after the change.

If the administrator ignores dependencies, the upgrade could cause unexpected downtime for multiple services.

4. Types of dependencies

- Hardware dependencies: Software or services rely on specific hardware, such as network cards or storage devices.
- Software dependencies: An application relies on an operating system, library, or another application.
- Network dependencies: Services rely on DNS, DHCP, routers, or network connectivity.
- Service dependencies: One service requires another service to operate correctly.
