---
description: How ARK sets the operating and storage temperature ratings on its hardware pages.
---

# Temperature Ratings

ARK rates each board's operating and storage temperature from the datasheets of the parts on it. The rating is the narrowest range among those parts, so a single part sets each end. That part is usually a supercapacitor, an LED or a connector rather than the processor or sensors, so the ratings are conservative.

The ratings come from datasheets, not from thermal testing, and we haven't tested any board beyond its rating. Each range is the temperature of the parts themselves, so it applies to the board rather than to the air around the vehicle.

Where a part has no published storage range, its operating range counts for storage too. That's why many boards list the same range for both.
