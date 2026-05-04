# @performance/reasonable-gps-use-check

Apps without continuous tasks are not allowed to use location services when they are running in the background.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@performance/reasonable-gps-use-check": "suggestion",
  }
}

#### Options

This rule is not configurable.

#### Example of Correct Code

import { UIAbility } from '@kit.AbilityKit';
import { geoLocationManager } from '@kit.LocationKit';

export default class EntryAbility extends UIAbility {
  onForeground(): void {
    // Create a location request based on service requirements in the foreground.
    let requestInfo: geoLocationManager.LocationRequest = {
      'priority': geoLocationManager.LocationRequestPriority.ACCURACY,
      'timeInterval': 0,
      'distanceInterval': 0,
      'maxAccuracy': 0
    };
    let locationChange = (location: geoLocationManager.Location): void => {
      console.log('locationChanger:data:' + JSON.stringify(location));
    };
    // Listen for location changes.
    geoLocationManager.on('locationChange', requestInfo, locationChange);
  }

  onBackground(): void {
    // Cancel listening when the app runs in the background.
    geoLocationManager.off('locationChange');
  }
}

#### Example of Incorrect Code

import { UIAbility } from '@kit.AbilityKit';
import { geoLocationManager } from '@kit.LocationKit';

export default class EntryAbility extends UIAbility {
  onForeground(): void {
    // Create a location request based on service requirements in the foreground.
    let requestInfo: geoLocationManager.LocationRequest = {
      'priority': geoLocationManager.LocationRequestPriority.ACCURACY,
      'timeInterval': 0,
      'distanceInterval': 0,
      'maxAccuracy': 0
    };
    let locationChange = (location: geoLocationManager.Location): void => {
      console.log('locationChanger:data:' + JSON.stringify(location));
    };
    // Listen for location changes.
    geoLocationManager.on('locationChange', requestInfo, locationChange);
  }

  onBackground(): void {
  }
}

#### Rule Set

plugin:@performance/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
