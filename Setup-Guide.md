# Setup
## Prerequisites
  * Open EdX (hawthorn or later) instance. ([Installation link](https://github.com/edx/devstack))
  * NodeBB (v1.10.x or above) instance. ([Installation link](https://docs.nodebb.org/installing/os/ubuntu/))

## Steps
  * **Using openedx-devstack ( You need to do all the settings )**
    1. Configure your fresh edx devstack instance using [Readme](https://docs.nodebb.org/installing/os/ubuntu/) of openedx_edly_discussion.
    2. Generate a master token for API access of NodeBB using this [link](https://github.com/edly-io/openedx-edly-discussion/wiki/Generating-Master-Token).
    3. Follow the [Installation guide steps](https://github.com/edly-io/nodebb-plugin-openedx-discussion/blob/master/README.md) of nodebb-plugin-openedx-discussion to integrate nodebb-plugin-openedx-discussion plugin in your NodeBB instance.

  *  **Using openedx-nodebb-devstack ( Ready to Use - Already configured with all the settings )**
   Just follow this [link](https://github.com/edly-io/openedx-nodebb-devstack/wiki/Devstack-Setup) and you are all done.

## Enable Discussion in a Course:
  - Open your desired course from studio
  - Go to the Advance Settings from Settings tab of the Course
  - Add `"openedx_edly_discussion"` to the Advance module list and save it.
