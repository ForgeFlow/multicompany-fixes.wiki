- **Description of the issue/feature this PR addresses:**

***The business requirement***
We are currently engaged in a project where a company needs to operate simultaneously on various companies. Employees operate across the multiple companies, and want to access fast to data relevant to their job role, irrespective of the company that this data belongs to. Users expect that the company is derived in the flow correctly, possibly from other organizational elements (e.g. sales team, warehouse,...).

Some examples:
* An accounting clerk reconciles the bank accounts for 10 companies daily. She wants to see all bank accounts in the same dashboard, and reconcile each one. It is assumed that inherently when she reconciles payments from bank of a given company, she should only be able to match with invoices from the same company!
* A warehouse manager is in charge of 10 warehouses of 10 different small companies. He wants to quickly see all pickings for his warehouses. He will then prepare and ship. He is not concerned at all about what company do they belong to. He should assume that it is the same as the originating sales order.
* ...

By the way, this is how SAP has worked forever, and users loved that (well, just assumed it was the correct way do operate).

So, as a summary, the system must:
* Quickly provide all data that is relevant to a user, regardless of the company (as long as he has permissions for that company).
* The overall business process must be inherently consistent company-wise (e.g. same company in lead->sale order->picking->invoice->payment), 

***The technical approach***
We have been analyzing the current status of multi-company in Odoo, and here are the high-level areas that in our opinion need addressing:

1. **Security rules**. A user should be able to display all the data for the companies he is allowed to operate on, not on the basis of the current company.
2. **Provide correct domain information**: If you create an invoice, for company A, obviously you should not be see or be able to select a tax from company B.
3. **Company-wise consistent processes**: e.g. same company in lead->sale order->picking->invoice->payment
4. **Company-wise consistency of the relational data model**. You cannot change the company of a journal, if it would introduce an inconsistency with the company of the invoices that the journal is assigned to.

Odoo needs a system of checking to ensure that Odoo develops but with multi-company in mind. 

***Current solution (WIP)***
We have been working in this issue for some time in v10 (you can view our work in https://github.com/Eficent/multicompany-fixes/tree/10.0) that attempt to address for now points 2, 3 and 4. For example, we have an approach in property fields, that allows the user to maintain the property fields without need to change the company.

While addressing this, we realized that there exists some generic patterns that could be reduced and simplified by adding few methods in the base, and thus a lot of work would be saved.

This PR attempts to resolve points 2 (partly), 3 and 4 in a more generic way, from the framework perspective. 

Bear in mind that tests on this PR will fail, due to inconsistencies in data (point 4).
