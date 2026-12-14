.. Copyright 2021 – present, UBC EOAS MOAD Group and The University of British Columbia
..
.. Licensed under the Apache License, Version 2.0 (the "License");
.. you may not use this file except in compliance with the License.
.. You may obtain a copy of the License at
..
..    https://www.apache.org/licenses/LICENSE-2.0
..
.. Unless required by applicable law or agreed to in writing, software
.. distributed under the License is distributed on an "AS IS" BASIS,
.. WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
.. See the License for the specific language governing permissions and
.. limitations under the License.

.. SPDX-License-Identifier: Apache-2.0

*****************************************************
How to Add a Kernel to :kbd:`moacean_parcels.kernels`
*****************************************************

In summary,
the steps you need to follow to add a kernel to this package are:

#. Put your kernel function and related particle class code in a module in the
   :file:`MoaceanParcels/moacean_parcels/kernels/` directory.
   Please see :ref:`KernelModules` for details.

#. Register your kernel function and particle class in the
   :file:`MoaceanParcels/moacean_parcels/kernels/__init__.py` file.
   Please see :ref:`KernelAndParticleRegistration` for details.

#. Add your kernel function and particle class to the automatic documentation generator in the
   :file:`MoaceanParcels/docs/kernels/kernel_functions.rst` file.
   Please see :ref:`KernelAndParticleAutoDoc` for details.

#. Add a notebook that explains the design of your kernel function and particle class to the
   :file:`MoaceanParcels/docs/kernels/kernel_example_notebooks/particle_behaviour_kernels/`
   directory and :file:`index.rst` file therein,
   or the
   :file:`MoaceanParcels/docs/kernels/kernel_example_notebooks/recovery_kernels/` directory
   and :file:`index.rst` file.
   Please see :ref:`KernelExampleNotebooks` for details.

The details of what to do and how to do it for each of those steps are provided in the sections
below:


.. _KernelModules:

Kernel Modules
==============

A kernel module is a :kbd:`.py` file that contains the code of your kernel function,
and an associated particle class (if applicable).

Conventions
-----------

* Use one module per kernel.
  :file:`MoaceanParcels/moacean_parcels/kernels/DeleteParticle.py`
  is an example of a kernel module.

* The name of the kernel module is the same as the name of the kernel function it contains.

* `Parcels`_ style is to write kernel function names and particle class names in camel-case
  (capitalized words jammed together with no spaces).
  Examples:

  * :py:func:`AdvectionRK4`
  * :py:func:`AdvectionDiffusionM1`
  * :py:func:`DeleteParticle`
  * :py:class:`ParticleClass`

  .. _Parcels: https://parcels-code.org/

  Note that this is different to the usual Python convention of using snake-case
  (lower case words separated by underscores)
  for function and module names and camel-case for class names.
  However,
  one of the principles of the `Python style guide`_ is that consistency within
  a project is important.
  So,
  we adopt the Parcels style in this package.

  .. _Python style guide: https://peps.python.org/pep-0008/


Copyright Notice
----------------

Please include this copyright notice in a comment block at the top of your module:

.. code-block::

   # Copyright 2021 – present, UBC EOAS MOAD Group and The University of British Columbia
   #
   # Licensed under the Apache License, Version 2.0 (the "License");
   # you may not use this file except in compliance with the License.
   # You may obtain a copy of the License at
   #
   #    https://www.apache.org/licenses/LICENSE-2.0
   #
   # Unless required by applicable law or agreed to in writing, software
   # distributed under the License is distributed on an "AS IS" BASIS,
   # WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   # See the License for the specific language governing permissions and
   # limitations under the License.

   # SPDX-License-Identifier: Apache-2.0


Kernel Function Signature
-------------------------

Kernel function definition statements *must* be like:

.. code-block:: python

   def KernelName(particles, fieldset):

That is,
a Parcels v4 kernel function must accept exactly two arguments.
The conventional names of those arguments are :kbd:`particles, fieldset`.
In Parcels v4, kernels operate over vectorized particle arrays (`particles`),
and the current particle timestamps are accessed via :py:attr:`particles.time`
rather than a separate :kbd:`time` parameter.
See the `Parcels conceptual workflow`_ and `Kernel loop`_ guides for details on how
kernels interact with :py:class:`parcels.ParticleSet` and :py:class:`parcels.FieldSet`.

As noted above,
the `Parcels`_ style is to write kernel function names in camel-case
(capitalized words jammed together with no spaces).


Particle Class Sub-classing
---------------------------

When a kernel requires custom particle attributes beyond the defaults provided by
:py:class:`parcels.Particle`,
define a particle class by sub-classing :py:class:`parcels.ParticleClass`
(or :py:class:`parcels.Particle`) and declaring attributes with :py:class:`parcels.Variable`:

.. code-block:: python

   from parcels import ParticleClass, Variable


   class VectorParticle(ParticleClass):
       u_vel = Variable("u_vel", dtype=np.float32, initial=0.0)
       v_vel = Variable("v_vel", dtype=np.float32, initial=0.0)

In Parcels v4, Just-In-Time (JIT) compilation was removed in favor of
:py:class:`parcels.ParticleClass` and :py:class:`parcels.Particle`
(`xarray`- and `uxarray`-backed execution without separate `JITParticle` and
`ScipyParticle` compilation modes). This allows kernels to call functions and use
:kbd:`numpy` or :kbd:`scipy` methods directly while keeping the codebase simpler
to debug and maintain. Please see the
`Parcels v4 philosophy`_ documentation for the rationale behind dropping JIT
support and how v4 handles particle execution.

Variables defined on a particle class provide a way to pass particle-level state
and attributes to a kernel function in addition to :kbd:`fieldset` and
:py:attr:`particles.time`.

As noted above,
Python and `Parcels`_ style is to write particle class names in camel-case
(capitalized words jammed together with no spaces).


.. _KernelFunctionDocstrings:

Kernel Function Docstrings
--------------------------

Docstrings are triple-quoted comment blocks that follow immediately after
function :kbd:`def` statements.
The docstring in your kernel function provides the documentation that is
rendered in the :ref:`MOAD-KernelFunctions` section of these docs
(see :ref:`KernelAndParticleAutoDoc` for details of how that happens).

Your docstring should have for parts:

#. A description of what the kernel does

#. A code example of how to use the kernel

#. A reference to where the :ref:`example notebook <KernelExampleNotebooks>` for your
   kernel is stored

#. Descriptions and type annotations for the two arguments that the kernel function accepts

Here is an example of a complete kernel function docstring:

.. code-block:: python

    """Delete particles that have gone out of bounds during execution
    of the simulation and log their IDs as well as information
    about where and when they were lost.

    This kernel is intended for use as a status handling kernel
    for :py:attr:`parcels.StatusCode.ErrorOutOfBounds` or
    :py:attr:`parcels.StatusCode.ErrorThroughSurface` conditions.

    Example usage:

    .. code-block:: python

        from parcels import StatusCode
        from moacean_parcels.kernels import DeleteParticle

        # ...

        def HandleOutOfBounds(particles, fieldset):
            out_of_bounds = particles.state == StatusCode.ErrorOutOfBounds
            if np.any(out_of_bounds):
                DeleteParticle(particles[out_of_bounds], fieldset)

        pset.execute(
            [AdvectionRK4, HandleOutOfBounds],
            # ...
        )

    For a more detailed usage example,
    please see the example notebook for this kernel in the
    :ref:`RecoveryKernelExampleNotebooks` section.

    :param particles: Particles being advected or evaluated by the kernel.
    :type particles: :py:class:`parcels.ParticleSet`

    :param fieldset: Hydrodynamic fields that are moving the particles.
    :type fieldset: :py:class:`parcels.FieldSet`
    """

.. important:: Indentation is important in docstrings, the same way it is in Python code.

Breaking that down into the four parts:

#. The description of what the kernel does is:

   .. code-block:: restructuredtext

      """Delete particles that have gone out of bounds during execution
      of the simulation and log their IDs as well as information
      about where and when they were lost.

      This kernel is intended for use as a status handling kernel
      for :py:attr:`parcels.StatusCode.ErrorOutOfBounds` or
      :py:attr:`parcels.StatusCode.ErrorThroughSurface` conditions.

   This is mostly free text,
   though recovery kernels should make reference to the
   :py:class:`parcels.StatusCode` states that they handle as shown here.

#. The code example of how to use the kernel is a Sphinx :kbd:`code-block` directive
   containing the example code.
   Ellipses in the code block must be marked as comments so that the block is valid Python.
   In the example above,
   the code example part is:

   .. code-block:: restructuredtext

        Example usage:

        .. code-block:: python

           from parcels import StatusCode
           from moacean_parcels.kernels import DeleteParticle

           # ...

           def HandleOutOfBounds(particles, fieldset):
               out_of_bounds = particles.state == StatusCode.ErrorOutOfBounds
               if np.any(out_of_bounds):
                   DeleteParticle(particles[out_of_bounds], fieldset)

           pset.execute(
               [AdvectionRK4, HandleOutOfBounds],
               # ...
           )

#. The reference to where the :ref:`example notebook <KernelExampleNotebooks>` for your
   kernel is stored can be pretty much verbatim:

   .. code-block:: restructuredtext

      For a more detailed usage example,
      please see the example notebook for this kernel in the
      :ref:`RecoveryKernelExampleNotebooks` section.

   For particle behaviour kernels,
   change the reference label to :kbd:`ParticleBehaviourKernelExampleNotebooks`.

#. You can copy and paste the following for the descriptions and type annotations
   of the two arguments that the kernel function accepts:

   .. code-block:: restructuredtext

      :param particles: Particles being advected or evaluated by the kernel.
      :type particles: :py:class:`parcels.ParticleSet`

      :param fieldset: Hydrodynamic fields that are moving the particles.
      :type fieldset: :py:class:`parcels.FieldSet`
      """


.. _KernelAndParticleRegistration:

Kernel Function and Particle Class Registration
===============================================

One of the design goals of this package is to enable kernel functions and particle classes
to be imported from it using clean,
intuitive import statements like:

.. code-block:: python

   from moacean_parcels.kernels import DeleteParticle

To make that possible with the naming convention we have adopted for kernel modules and the
functions they contain,
it is necessary to "register" kernel functions and particle classes in the
:file:`MoaceanParcels/moacean_parcels/kernels/__init__.py` file.
The :py:func:`moacean_parcels.kernels.DeleteParticle` function is registered with the line:

.. code-block:: python

   from .DeleteParticle import DeleteParticle

That line uses Python relative import syntax to import the function called
:py:func:`~moacean_parcels.kernels.DeleteParticle` from the module called
:py:mod:`moacean_parcels.kernels.DeleteParticle` in the
:file:`MoaceanParcels/moacean_parcels/kernels/` directory.
It puts the :py:func:`~moacean_parcels.kernels.DeleteParticle` function into
the :py:obj:`moacean_parcels.kernels` namespace so that import statements like:

.. code-block:: python

   from moacean_parcels.kernels import DeleteParticle

work cleanly.

If you have defined a particle class in your kernel module,
it also needs to have a registration line in the
:file:`MoaceanParcels/moacean_parcels/kernels/__init__.py` file.


.. _KernelAndParticleAutoDoc:

Kernel Function and Particle Class Auto-Documentation
=====================================================

We use the `Sphinx autodoc extension`_ to pull the documentation for kernel functions
and particle classes from the code docstrings.

.. _Sphinx autodoc extension: https://www.sphinx-doc.org/en/master/usage/extensions/autodoc.html

Provided that you have followed the instructions in the :ref:`KernelModules` section about writing
your docstrings,
adding the documentation of your code to the :ref:`MOAD-KernelFunctions` section is a simple matter
of adding a title and an :kbd:`autofunction` directive to the appropriate section of the
:file:`MoaceanParcels/docs/kernels/kernel_functions.rst` file.
For example:

.. code-block:: restructuredtext

   :py:func:`DeleteParticle`
   -------------------------

   .. autofunction:: moacean_parcels.kernels.DeleteParticle

For a particle class:

* use :kbd:`:py:class:` in the title
* use the :kbd:`autoclass` directive

Please ensure the underline below your title is at least as long as the title.
It can be longer,
but Sphinx will complain if it is shorter.

If you check the documentation,
either by :ref:`building it locally <MoaceanParcelsBuildingTheDocumentation>`,
or after it has been
`rendered on readthedocs`_,
and find that your kernel or particle class documentation is missing or incomplete,
the likely cause is a reStructuredText syntax error in your docstring.
Check the docstrings of other kernel functions or particle classes or reach out for help on the
:kbd:`#oceanparcels` or :kbd:`#moad-python-notes` Slack channels.

.. _rendered on readthedocs: https://moaceanparcels.readthedocs.io/en/latest/


.. _KernelExampleNotebooks:

Kernel Example Notebooks
========================

We use the `nbsphinx`_ extension for Sphinx to enable Jupyter notebooks to be included as
pages in this documentation.

.. _nbsphinx: https://nbsphinx.readthedocs.io/en/latest/

It is highly recommended that you create a notebook that explains the purpose and features of
your kernels and particle classes,
and provides an example of their use.
To add your notebook to this documentation:

#. Store your notebook in one of the sub-directories of
   :file:`MoaceanParcels/docs/kernels/kernel_example_notebooks/`:

   * :file:`MoaceanParcels/docs/kernels/kernel_example_notebooks/particle_behaviour_kernels/`
     is for particle behaviour kernels and their associated particle classes

   * :file:`MoaceanParcels/docs/kernels/kernel_example_notebooks/recovery_kernels/`
     is for error recovery kernels

   To make it easy for people to find the example notebook associated with a given kernel module
   we use the convention of making the name of the notebook file the same as that of the module
   with :kbd:`-example` appended.
   For example,
   the example notebook for the :file:`MoaceanParcels/moacean_parcels/kernels/DeleteParticle.py`
   recovery kernel is
   :file:`MoaceanParcels/docs/kernels/kernel_example_notebooks/recovery_kernels/DeleteParticle-example.ipynb`.

#. Add the name of your notebook to the :kbd:`toctree` section of the :file:`index.rst` file
   in the directory where you stored it.
   Be sure to include the :kbd:`.ipynb` extension to signal to Sphinx that it should use `nbsphinx`_
   to parse the notebook instead of trying to read it as reStructuredText.
   Example:

   .. code-block:: restructuredtext

      .. toctree::
         :caption: Contents:

         DeleteParticle-example.ipynb

   The title in the first cell of your notebook will be used as the section title in the docs
   table of contents.


.. _Parcels v4 philosophy: https://docs.parcels-code.org/en/latest/development/v4_philosophy.html
.. _Parcels conceptual workflow: https://docs.parcels-code.org/en/latest/user_guide/gettingstarted_concepts.html
.. _Kernel loop: https://docs.parcels-code.org/en/latest/user_guide/kernels_loopexplanation.html
