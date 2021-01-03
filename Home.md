## Changes

### Major changes

-   Use [`hexapod-kinematics-library`](https://github.com/mithi/hexapod-kinematics-library) for computations, replacing previous `src/hexapod`
-   Refactor [`App`](https://github.com/mithi/hexapod-irl/blob/0d0bb156b7c79b2c7945e9793f6bf11b56866e68/src/App.js) component from class component to function component
-   Add [function](https://github.com/mithi/hexapod-irl/blob/0d0bb156b7c79b2c7945e9793f6bf11b56866e68/src/App.js#L29) to transform pose wrt to physical servo configuration of my  hexapod robot.
-   Modify `App` component to broadcast pose to the world via [PubNub](https://pubnub.com)
-   Add code to run on a physical robot ([a `johnny-five` script](https://github.com/mithi/hexapod-irl/blob/dev/src/TEST_J52.js))

### Other minor changes

-   Remove tests and test related files
-   Remove google analytics and service worker
-   Landing page texts
-   Change slider parameters `./src/components/vars.js`
-   Change default dimensions `./src/templates/hexapodParams.js`

## Measurements

-   front: 400
-   side: 750
-   middle: 650
-   coxia: 300
-   femur: 850
-   tibia: 1200

