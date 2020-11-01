Latest Announcements from the SALib team


# Announcement: SALib v1.4 development pre-release

On behalf of the SALib development team I'm pleased to announce that a new
development release is available via PyPI. Try it out with:

```bash
pip install --pre salib==1.4.0.dev2
```

Report any issues that may occur over [here](https://github.com/SALib/SALib/issues/new).

Some upcoming feature highlights:

- Improved documentation and an FAQ
- Better plotting support
- Expanded support for different sampling distributions
- FAST and RBD-FAST methods now estimate confidence intervals as well
- Uniform `print_to_console` using DataFrames

Features considered experimental for this release include:

- implementation of the High Dimensional Model Reduction method (thanks to @sahin-abdullah)
- The Lake Problem (given in [Hadka et al., 2015](https://dx.doi.org/10.1016/j.envsoft.2015.07.014); [Kwakkel et al., 2017](https://dx.doi.org/10.1016/j.envsoft.2017.06.054))
- A new approach to using SALib, based on method chaining
- Out-of-the-box parallel model evaluation

Report any issues that may occur over [here](https://github.com/SALib/SALib/issues/new).

Any and all feedback is appreciated.