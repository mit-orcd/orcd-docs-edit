# Compute Services

Researchers can upgrade their [base-level](../running-jobs/overview.md#partitions) computing service for a per-account monthly account maintenance fee to get:

- Higher priority access to available compute resources
- Higher compute resource limits
- Longer job times
- Access to advance rentals

The current resource limits for Standard and Advanced accounts on the
`mit_normal` and `mit_normal_gpu` [partitions](../running-jobs/overview.md#partitions) are:

| Account level | `mit_normal` CPU cores | `mit_normal` time limit | `mit_normal_gpu` GPUs | `mit_normal_gpu` time limit | Memory | Priority |
|---------------|-----------------------:|------------------------:|----------------------:|----------------------------:|-------:|----------|
| Standard      | 256                    | 2 days                  | 2                     | 1 day                       | 1024 GB | Medium  |
| Advanced      | 512                    | 4 days                  | 4                     | 2 days                      | 2048 GB | Higher  |

!!! question "What does Medium and Higher Priority Mean?"
    With each account level you get an additional boost in Priority. Priority is a quantity that the scheduler uses to decide the order in which jobs run. It has a number of components, one of these is boosted with the Standard and Advanced account jobs. If three identical jobs were submitted at the base, Standard, and Advanced account levels, as resources become available the Advanced job would run first, Standard second, and base job third.

Once your account has been upgraded you will be provided a QOS and account string that you will need to add to your job flags to use your new allocations.

The charge for each can be found on the main ORCD site [Storage and Compute Services](https://orcd.mit.edu/resources/storage-and-compute-services) page.

For any questions or to upgrade your account please reach out to us at <orcd-help@mit.edu>.

## Advance Rental Reservations

Advance rental reservations are available to those with a Standard or Advanced account level. These reservations provide researchers guaranteed time slots for specific compute equipment, subject to availability and request lead time. We do this through reservations in Slurm.

The charge can be found on the main ORCD site [Storage and Compute Services](https://orcd.mit.edu/resources/storage-and-compute-services) page.

Be sure to test your code thoroughly before setting up a reservation. Reservations cannot be changed or canceled 24 hours after they've been created. You should be completely ready to run your application once your reservation starts.

When your reservation is set up we will provide additional job flags that you will need to use to run jobs during your reservation.

For any questions or to request an advanced rental reservation please reach out to us at <orcd-help@mit.edu>.
