**index.route.js**
```javascript
const express = require('express');
const graphics = require('./graphic.route');
const paintings = require('./painting.route');

const router = express.Router();

router.use('/graphics', graphics);
router.use('/paintings', paintings);

module.exports = router;
```


**graphic.route.js**
```javascript
const express = require('express');
const router = express.Router({ mergeParams: true });
const graphicController = require('../controllers/graphic.controller');

router.route('/')
    .get(graphicController.getAll);
router.route('/timeline')
    .get(graphicController.getTimelineList);
router.route('/search')
    .get(graphicController.FullTextSearch);
router.route('/getFilters')
    .get(graphicController.getFilterData);
router.route('/getGraphic')
    .get(graphicController.getSingleGraphic);
module.exports = router;
```

**painting.route.js**
```javascript
const express = require('express');
const router = express.Router({ mergeParams: true });
const paintingController = require('../controllers/painting.controller');

router.route('/')
    .get(paintingController.getAll);
router.route('/timeline')
    .get(paintingController.getTimelineList);
router.route('/search')
    .get(paintingController.FullTextSearch);
router.route('/getFilters')
    .get(paintingController.getFilterData);
router.route('/getPainting')
    .get(paintingController.getSinglePainting);
module.exports = router;

```
