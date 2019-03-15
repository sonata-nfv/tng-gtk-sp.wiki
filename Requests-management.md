This wiki page is part of the [design documentation](design-documentation) of the [`tng-gtk-sp`](https://github.com/sonata-nfv/tng-gtk-sp) module.

# Context
Requests are made to the SP to make a service (or other entity in the future) evolve in its life-cycle.

Due to the asynchronous nature of the [MANO](https://github.com/sonata-nfv/son-mano-framework) and of the VIMs/WIMs used by it, **requesting** a change is also an asynchronous process.

The complete process is shown in the next two figures (Figures 5.7 and 5.8 from the [D2.2 Architecture Design](http://5gtango.eu/documents/D22_v1.pdf) project deliverable).

<p align="center"><img src="https://github.com/sonata-nfv/tng-gtk-sp/wiki/images/Fig5-7_Service_instantiation_I.png" /></p>

<p align="center"><img src="https://github.com/sonata-nfv/tng-gtk-sp/wiki/images/Fig5-8_Service_instantiation_II.png" /></p>

The most common request is for service instantiations. This request is usually done by a **customer** in the [Portal](https://github.com/sonata-nfv/tng-portal).

# Examples
For examples on how to use these requests, please take a look at the available [usage documentation](usage-documentation), namely:

* [Service instantiation or termination](service-instantiation-or-termination);
* [Slice instantiation or termination](slice-instantiation-or-termination);
* [Service scaling out or in](service-scaling-out-or-in);

