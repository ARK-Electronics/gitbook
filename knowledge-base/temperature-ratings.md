---
description: How ARK sets the operating and storage temperature ratings on its hardware pages.
---

# Temperature Ratings

ARK rates each board's operating and storage temperature from the datasheets of the parts on it. The rating is the narrowest range among those parts, so a single part sets each end. On many boards that part is a supercapacitor, an LED or a connector rather than the processor or sensors, which makes those ratings conservative. On others, such as the optical flow sensors, the sensor itself sets the range.

The ratings come from datasheets, not from thermal testing, and we haven't tested any board beyond its rating.

Where a part has no published storage range, its operating range counts for storage too. That's why many boards list the same range for both.
