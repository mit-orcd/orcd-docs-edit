# Compute Services

Researchers can upgrade their [base-level](../running-jobs/overview.md#partitions) computing service for a per-account monthly account maintenance fee to get:

- Higher priority access to available compute resources
- Higher compute resource limits
- Longer job times
- Access to advance rentals

The current resource limits for Standard and Advanced accounts are:

`mit_normal` [partition](../running-jobs/overview.md#partitions)

| Account level | CPU cores | Memory  | Time limit | Priority |
|---------------|----------:|--------:|------------|----------|
| Standard      | 256       | 1024 GB | 2 days     | Medium   |
| Advanced      | 512       | 2048 GB | 4 days     | Higher   |

`mit_normal_gpu` [partition](../running-jobs/overview.md#partitions)

| Account level | GPUs | Memory  | Time limit | Priority |
|---------------|-----:|--------:|------------|----------|
| Standard      | 2    | 1024 GB | 1 day      | Medium   |
| Advanced      | 4    | 2048 GB | 2 days     | Higher   |


!!! question "What does Medium and Higher Priority Mean?"
    With each account level you get an additional boost in Priority. Priority is a quantity that the scheduler uses to decide the order in which jobs run. It has a number of components, one of these is boosted with the Standard and Advanced account jobs. If three identical jobs were submitted at the base, Standard, and Advanced account levels, as resources become available the Advanced job would run first, Standard second, and base job third.

Once your account has been upgraded you will be provided a QOS and account string that you will need to add to your job flags to use your new allocations.

The price for each can be found on the main ORCD site [Storage and Compute Services](https://orcd.mit.edu/resources/storage-and-compute-services) page.

To request an upgraded account, email [orcd-help@mit.edu](mailto:orcd-help@mit.edu?subject=Upgrade%20Account%20Request&body=I%20would%20like%20to%20upgrade%20my%20Engaging%20account.%0A%0AUsername(s)%3A%20%0ALevel%3A%0AMIT%20cost%20object%3A%0API%20Kerberos%3A%20%0AFinancial%20admin%2C%20Kerberos%3A) with the following information:

```text
Username(s): the Kerberos username(s) of the account(s) to upgrade
Level: Standard or Advanced
MIT Cost object: the cost object to be charged
PI Kerberos: the Kerberos username of the PI
Financial admin Kerberos: the Kerberos username of the financial admin in your dept.
```

For any other questions about account levels, please reach out to us at <orcd-help@mit.edu>.

## Advance Rental Reservations

Advance rental reservations are available to those with a Standard or Advanced account level. These reservations provide researchers guaranteed time slots for specific compute equipment, subject to availability and request lead time. We do this through reservations in Slurm.

The price can be found on the main ORCD site [Storage and Compute Services](https://orcd.mit.edu/resources/storage-and-compute-services) page.

Be sure to test your code thoroughly before setting up a reservation. Reservations cannot be changed or canceled 24 hours after they've been created. You should be completely ready to run your application once your reservation starts.

When your reservation is set up we will provide additional job flags that you will need to use to run jobs during your reservation.

For any questions or to request an advanced rental reservation please reach out to us at <orcd-help@mit.edu>.
