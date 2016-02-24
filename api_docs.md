##  

#### POST /todos



### Query Parameters
| Parameter | Value |
| --------- | ----- |
| todo | {"title"=>"Valid title", "is_completed"=>false} |

### Response
**Status: 200**

**Response Headers**

| Field | Value |
| ----- | ----- |
| X-Frame-Options | SAMEORIGIN |
| X-XSS-Protection | 1; mode=block |
| X-Content-Type-Options | nosniff |
| Set-Cookie | request_method=POST; path=/ |
| Content-Type | application/json; charset=utf-8 |

**JSON Example**
```json
{
  "todo": {
    "id": 165,
    "title": "Valid title",
    "is_completed": false
  }
}
```



=================================================================================
##  

#### GET /todos



### Query Parameters
| Parameter | Value |
| --------- | ----- |
| none | nil |

### Response
**Status: 200**

**Response Headers**

| Field | Value |
| ----- | ----- |
| X-Frame-Options | SAMEORIGIN |
| X-XSS-Protection | 1; mode=block |
| X-Content-Type-Options | nosniff |
| Content-Type | application/json; charset=utf-8 |

**JSON Example**
```json
{
  "todos": [
    {
      "id": 1,
      "title": "strategize scalable eyeballs",
      "is_completed": false
    },
    {
      "id": 2,
      "title": "integrate user-centric initiatives",
      "is_completed": false
    },
    {
      "id": 3,
      "title": "iterate enterprise schemas",
      "is_completed": false
    },
    {
      "id": 4,
      "title": "deliver bleeding-edge architectures",
      "is_completed": true
    },
    {
      "id": 5,
      "title": "extend web-enabled niches",
      "is_completed": true
    },
    {
      "id": 6,
      "title": "exploit e-business e-tailers",
      "is_completed": true
    },
    {
      "id": 7,
      "title": "facilitate leading-edge e-tailers",
      "is_completed": true
    },
    {
      "id": 8,
      "title": "target distributed markets",
      "is_completed": true
    },
    {
      "id": 9,
      "title": "orchestrate B2C bandwidth",
      "is_completed": false
    },
    {
      "id": 10,
      "title": "streamline transparent technologies",
      "is_completed": true
    },
    {
      "id": 11,
      "title": "benchmark virtual web services",
      "is_completed": true
    },
    {
      "id": 12,
      "title": "facilitate proactive infrastructures",
      "is_completed": false
    },
    {
      "id": 13,
      "title": "transform seamless infrastructures",
      "is_completed": false
    },
    {
      "id": 14,
      "title": "architect back-end methodologies",
      "is_completed": false
    },
    {
      "id": 15,
      "title": "implement B2C deliverables",
      "is_completed": true
    },
    {
      "id": 16,
      "title": "leverage global functionalities",
      "is_completed": false
    },
    {
      "id": 17,
      "title": "implement dot-com e-markets",
      "is_completed": false
    },
    {
      "id": 18,
      "title": "incentivize rich bandwidth",
      "is_completed": false
    },
    {
      "id": 19,
      "title": "optimize web-enabled synergies",
      "is_completed": false
    },
    {
      "id": 20,
      "title": "embrace extensible schemas",
      "is_completed": false
    },
    {
      "id": 21,
      "title": "generate impactful relationships",
      "is_completed": false
    },
    {
      "id": 22,
      "title": "syndicate e-business vortals",
      "is_completed": false
    },
    {
      "id": 23,
      "title": "recontextualize strategic e-services",
      "is_completed": false
    },
    {
      "id": 24,
      "title": "aggregate mission-critical solutions",
      "is_completed": true
    },
    {
      "id": 25,
      "title": "aggregate extensible systems",
      "is_completed": false
    },
    {
      "id": 26,
      "title": "unleash front-end portals",
      "is_completed": true
    },
    {
      "id": 27,
      "title": "transform interactive solutions",
      "is_completed": false
    },
    {
      "id": 28,
      "title": "grow virtual web services",
      "is_completed": false
    },
    {
      "id": 29,
      "title": "reinvent collaborative architectures",
      "is_completed": false
    },
    {
      "id": 30,
      "title": "generate dot-com e-commerce",
      "is_completed": true
    },
    {
      "id": 31,
      "title": "reintermediate extensible solutions",
      "is_completed": true
    },
    {
      "id": 32,
      "title": "optimize global models",
      "is_completed": true
    },
    {
      "id": 33,
      "title": "architect next-generation content",
      "is_completed": true
    },
    {
      "id": 34,
      "title": "transform killer markets",
      "is_completed": true
    },
    {
      "id": 35,
      "title": "engineer e-business mindshare",
      "is_completed": true
    },
    {
      "id": 36,
      "title": "integrate seamless eyeballs",
      "is_completed": false
    },
    {
      "id": 37,
      "title": "repurpose integrated e-services",
      "is_completed": true
    },
    {
      "id": 38,
      "title": "whiteboard frictionless convergence",
      "is_completed": true
    },
    {
      "id": 39,
      "title": "evolve impactful vortals",
      "is_completed": false
    },
    {
      "id": 40,
      "title": "visualize proactive niches",
      "is_completed": true
    },
    {
      "id": 41,
      "title": "reinvent sticky networks",
      "is_completed": true
    },
    {
      "id": 42,
      "title": "matrix B2C vortals",
      "is_completed": true
    },
    {
      "id": 43,
      "title": "target collaborative systems",
      "is_completed": false
    },
    {
      "id": 44,
      "title": "implement cutting-edge synergies",
      "is_completed": true
    },
    {
      "id": 45,
      "title": "incentivize impactful infomediaries",
      "is_completed": true
    },
    {
      "id": 46,
      "title": "syndicate robust metrics",
      "is_completed": true
    },
    {
      "id": 47,
      "title": "extend magnetic solutions",
      "is_completed": false
    },
    {
      "id": 48,
      "title": "orchestrate open-source vortals",
      "is_completed": false
    },
    {
      "id": 49,
      "title": "engage value-added platforms",
      "is_completed": false
    },
    {
      "id": 50,
      "title": "brand B2B models",
      "is_completed": false
    },
    {
      "id": 51,
      "title": "brand innovative e-services",
      "is_completed": false
    },
    {
      "id": 52,
      "title": "unleash mission-critical niches",
      "is_completed": true
    },
    {
      "id": 53,
      "title": "engineer cutting-edge supply-chains",
      "is_completed": false
    },
    {
      "id": 54,
      "title": "extend enterprise convergence",
      "is_completed": true
    },
    {
      "id": 55,
      "title": "seize revolutionary e-business",
      "is_completed": true
    },
    {
      "id": 56,
      "title": "innovate dot-com supply-chains",
      "is_completed": false
    },
    {
      "id": 57,
      "title": "evolve collaborative e-markets",
      "is_completed": false
    },
    {
      "id": 58,
      "title": "implement robust web services",
      "is_completed": true
    },
    {
      "id": 59,
      "title": "benchmark efficient web-readiness",
      "is_completed": true
    },
    {
      "id": 60,
      "title": "strategize seamless portals",
      "is_completed": false
    },
    {
      "id": 61,
      "title": "integrate synergistic initiatives",
      "is_completed": false
    },
    {
      "id": 62,
      "title": "reintermediate intuitive e-markets",
      "is_completed": true
    },
    {
      "id": 63,
      "title": "synthesize revolutionary synergies",
      "is_completed": false
    },
    {
      "id": 64,
      "title": "incentivize mission-critical solutions",
      "is_completed": false
    },
    {
      "id": 65,
      "title": "exploit clicks-and-mortar platforms",
      "is_completed": false
    },
    {
      "id": 66,
      "title": "transition value-added interfaces",
      "is_completed": false
    },
    {
      "id": 67,
      "title": "synthesize frictionless bandwidth",
      "is_completed": true
    },
    {
      "id": 68,
      "title": "revolutionize rich eyeballs",
      "is_completed": false
    },
    {
      "id": 69,
      "title": "facilitate wireless networks",
      "is_completed": false
    },
    {
      "id": 70,
      "title": "generate intuitive e-tailers",
      "is_completed": true
    },
    {
      "id": 71,
      "title": "transform world-class web-readiness",
      "is_completed": true
    },
    {
      "id": 72,
      "title": "aggregate efficient interfaces",
      "is_completed": false
    },
    {
      "id": 73,
      "title": "strategize best-of-breed functionalities",
      "is_completed": false
    },
    {
      "id": 74,
      "title": "deliver mission-critical ROI",
      "is_completed": true
    },
    {
      "id": 75,
      "title": "embrace real-time portals",
      "is_completed": true
    },
    {
      "id": 76,
      "title": "harness global paradigms",
      "is_completed": false
    },
    {
      "id": 77,
      "title": "productize B2C e-services",
      "is_completed": false
    },
    {
      "id": 78,
      "title": "visualize e-business infrastructures",
      "is_completed": true
    },
    {
      "id": 79,
      "title": "redefine vertical channels",
      "is_completed": true
    },
    {
      "id": 80,
      "title": "embrace collaborative markets",
      "is_completed": true
    },
    {
      "id": 81,
      "title": "recontextualize distributed e-business",
      "is_completed": false
    },
    {
      "id": 82,
      "title": "redefine robust functionalities",
      "is_completed": true
    },
    {
      "id": 83,
      "title": "benchmark granular models",
      "is_completed": false
    },
    {
      "id": 84,
      "title": "leverage 24/7 markets",
      "is_completed": false
    },
    {
      "id": 85,
      "title": "engage user-centric interfaces",
      "is_completed": true
    },
    {
      "id": 86,
      "title": "productize cross-media relationships",
      "is_completed": false
    },
    {
      "id": 87,
      "title": "target B2C systems",
      "is_completed": false
    },
    {
      "id": 88,
      "title": "scale global platforms",
      "is_completed": false
    },
    {
      "id": 89,
      "title": "synthesize back-end mindshare",
      "is_completed": false
    },
    {
      "id": 90,
      "title": "recontextualize value-added technologies",
      "is_completed": true
    },
    {
      "id": 91,
      "title": "productize world-class eyeballs",
      "is_completed": true
    },
    {
      "id": 92,
      "title": "orchestrate customized interfaces",
      "is_completed": false
    },
    {
      "id": 93,
      "title": "optimize intuitive action-items",
      "is_completed": false
    },
    {
      "id": 94,
      "title": "e-enable 24/7 systems",
      "is_completed": false
    },
    {
      "id": 95,
      "title": "strategize distributed interfaces",
      "is_completed": false
    },
    {
      "id": 96,
      "title": "aggregate web-enabled e-tailers",
      "is_completed": true
    },
    {
      "id": 97,
      "title": "transition out-of-the-box relationships",
      "is_completed": false
    },
    {
      "id": 98,
      "title": "envisioneer granular markets",
      "is_completed": true
    },
    {
      "id": 99,
      "title": "benchmark holistic infrastructures",
      "is_completed": true
    },
    {
      "id": 100,
      "title": "extend turn-key solutions",
      "is_completed": false
    },
    {
      "id": 101,
      "title": "strategize revolutionary experiences",
      "is_completed": false
    },
    {
      "id": 102,
      "title": "exploit intuitive architectures",
      "is_completed": true
    },
    {
      "id": 103,
      "title": "reinvent dot-com technologies",
      "is_completed": false
    },
    {
      "id": 104,
      "title": "iterate viral infrastructures",
      "is_completed": true
    },
    {
      "id": 105,
      "title": "maximize intuitive markets",
      "is_completed": true
    },
    {
      "id": 106,
      "title": "scale out-of-the-box solutions",
      "is_completed": true
    },
    {
      "id": 107,
      "title": "transition frictionless e-commerce",
      "is_completed": false
    },
    {
      "id": 108,
      "title": "utilize bricks-and-clicks platforms",
      "is_completed": false
    },
    {
      "id": 109,
      "title": "repurpose virtual methodologies",
      "is_completed": true
    },
    {
      "id": 110,
      "title": "facilitate strategic platforms",
      "is_completed": false
    },
    {
      "id": 111,
      "title": "whiteboard bleeding-edge infomediaries",
      "is_completed": true
    },
    {
      "id": 112,
      "title": "maximize B2B applications",
      "is_completed": true
    },
    {
      "id": 113,
      "title": "incubate 24/7 users",
      "is_completed": false
    },
    {
      "id": 114,
      "title": "deliver out-of-the-box markets",
      "is_completed": true
    },
    {
      "id": 115,
      "title": "seize cross-media architectures",
      "is_completed": false
    },
    {
      "id": 116,
      "title": "e-enable efficient e-tailers",
      "is_completed": false
    },
    {
      "id": 117,
      "title": "iterate holistic content",
      "is_completed": false
    },
    {
      "id": 118,
      "title": "whiteboard sexy methodologies",
      "is_completed": false
    },
    {
      "id": 119,
      "title": "reintermediate sticky infrastructures",
      "is_completed": false
    },
    {
      "id": 120,
      "title": "recontextualize efficient vortals",
      "is_completed": true
    },
    {
      "id": 121,
      "title": "deploy visionary supply-chains",
      "is_completed": true
    },
    {
      "id": 122,
      "title": "mesh web-enabled content",
      "is_completed": false
    },
    {
      "id": 123,
      "title": "integrate user-centric synergies",
      "is_completed": true
    },
    {
      "id": 124,
      "title": "embrace best-of-breed solutions",
      "is_completed": true
    },
    {
      "id": 125,
      "title": "architect clicks-and-mortar eyeballs",
      "is_completed": true
    },
    {
      "id": 126,
      "title": "leverage compelling e-services",
      "is_completed": true
    },
    {
      "id": 127,
      "title": "architect sticky niches",
      "is_completed": false
    },
    {
      "id": 128,
      "title": "morph best-of-breed e-business",
      "is_completed": false
    },
    {
      "id": 129,
      "title": "strategize viral portals",
      "is_completed": false
    },
    {
      "id": 130,
      "title": "empower intuitive action-items",
      "is_completed": false
    },
    {
      "id": 131,
      "title": "recontextualize efficient bandwidth",
      "is_completed": true
    },
    {
      "id": 132,
      "title": "matrix granular vortals",
      "is_completed": false
    },
    {
      "id": 133,
      "title": "repurpose granular deliverables",
      "is_completed": false
    },
    {
      "id": 134,
      "title": "syndicate synergistic infomediaries",
      "is_completed": true
    },
    {
      "id": 135,
      "title": "leverage user-centric content",
      "is_completed": false
    },
    {
      "id": 136,
      "title": "productize killer platforms",
      "is_completed": false
    },
    {
      "id": 137,
      "title": "redefine dynamic architectures",
      "is_completed": false
    },
    {
      "id": 138,
      "title": "cultivate end-to-end models",
      "is_completed": true
    },
    {
      "id": 139,
      "title": "integrate 24/7 e-commerce",
      "is_completed": false
    },
    {
      "id": 140,
      "title": "enhance sticky synergies",
      "is_completed": false
    },
    {
      "id": 141,
      "title": "transform best-of-breed infomediaries",
      "is_completed": true
    },
    {
      "id": 142,
      "title": "streamline front-end deliverables",
      "is_completed": true
    },
    {
      "id": 143,
      "title": "enhance scalable systems",
      "is_completed": false
    },
    {
      "id": 144,
      "title": "optimize world-class vortals",
      "is_completed": true
    },
    {
      "id": 145,
      "title": "transform collaborative relationships",
      "is_completed": false
    },
    {
      "id": 146,
      "title": "synthesize dot-com metrics",
      "is_completed": true
    },
    {
      "id": 147,
      "title": "expedite out-of-the-box content",
      "is_completed": false
    },
    {
      "id": 148,
      "title": "morph holistic content",
      "is_completed": true
    },
    {
      "id": 149,
      "title": "envisioneer bleeding-edge technologies",
      "is_completed": true
    },
    {
      "id": 150,
      "title": "recontextualize rich portals",
      "is_completed": true
    },
    {
      "id": 151,
      "title": null,
      "is_completed": null
    },
    {
      "id": 152,
      "title": null,
      "is_completed": null
    },
    {
      "id": 153,
      "title": "Test 2",
      "is_completed": false
    },
    {
      "id": 155,
      "title": "synthesize one-to-one action-items",
      "is_completed": true
    },
    {
      "id": 156,
      "title": "synthesize one-to-one action-items",
      "is_completed": true
    },
    {
      "id": 157,
      "title": "synthesize one-to-one action-items",
      "is_completed": true
    },
    {
      "id": 158,
      "title": "synthesize one-to-one action-items",
      "is_completed": true
    },
    {
      "id": 159,
      "title": "synthesize one-to-one action-items",
      "is_completed": true
    },
    {
      "id": 160,
      "title": "synthesize one-to-one action-items",
      "is_completed": true
    },
    {
      "id": 161,
      "title": "synthesize one-to-one action-items",
      "is_completed": true
    },
    {
      "id": 162,
      "title": "synthesize one-to-one action-items",
      "is_completed": true
    },
    {
      "id": 163,
      "title": "synthesize one-to-one action-items",
      "is_completed": true
    },
    {
      "id": 164,
      "title": "synthesize one-to-one action-items",
      "is_completed": true
    }
  ]
}
```



=================================================================================
##  

#### POST /todos



### Query Parameters
| Parameter | Value |
| --------- | ----- |
| todo | {"title"=>"Valid title", "is_completed"=>false} |

### Response
**Status: 200**

**Response Headers**

| Field | Value |
| ----- | ----- |
| X-Frame-Options | SAMEORIGIN |
| X-XSS-Protection | 1; mode=block |
| X-Content-Type-Options | nosniff |
| Set-Cookie | request_method=POST; path=/ |
| Content-Type | application/json; charset=utf-8 |

**JSON Example**
```json
{
  "todo": {
    "id": 165,
    "title": "Valid title",
    "is_completed": false
  }
}
```



=================================================================================
## Get all TODOs

#### GET /todos

This endpoint returns all TODOs

### Query Parameters
| Parameter | Value |
| --------- | ----- |
| none | nil |

### Response
**Status: 200**

**Response Headers**

| Field | Value |
| ----- | ----- |
| X-Frame-Options | SAMEORIGIN |
| X-XSS-Protection | 1; mode=block |
| X-Content-Type-Options | nosniff |
| Content-Type | application/json; charset=utf-8 |

**JSON Example**
```json
{
  "todos": [
    {
      "id": 1,
      "title": "strategize scalable eyeballs",
      "is_completed": false
    },
    {
      "id": 2,
      "title": "integrate user-centric initiatives",
      "is_completed": false
    },
    {
      "id": 3,
      "title": "iterate enterprise schemas",
      "is_completed": false
    },
    {
      "id": 4,
      "title": "deliver bleeding-edge architectures",
      "is_completed": true
    },
    {
      "id": 5,
      "title": "extend web-enabled niches",
      "is_completed": true
    },
    {
      "id": 6,
      "title": "exploit e-business e-tailers",
      "is_completed": true
    },
    {
      "id": 7,
      "title": "facilitate leading-edge e-tailers",
      "is_completed": true
    },
    {
      "id": 8,
      "title": "target distributed markets",
      "is_completed": true
    },
    {
      "id": 9,
      "title": "orchestrate B2C bandwidth",
      "is_completed": false
    },
    {
      "id": 10,
      "title": "streamline transparent technologies",
      "is_completed": true
    },
    {
      "id": 11,
      "title": "benchmark virtual web services",
      "is_completed": true
    },
    {
      "id": 12,
      "title": "facilitate proactive infrastructures",
      "is_completed": false
    },
    {
      "id": 13,
      "title": "transform seamless infrastructures",
      "is_completed": false
    },
    {
      "id": 14,
      "title": "architect back-end methodologies",
      "is_completed": false
    },
    {
      "id": 15,
      "title": "implement B2C deliverables",
      "is_completed": true
    },
    {
      "id": 16,
      "title": "leverage global functionalities",
      "is_completed": false
    },
    {
      "id": 17,
      "title": "implement dot-com e-markets",
      "is_completed": false
    },
    {
      "id": 18,
      "title": "incentivize rich bandwidth",
      "is_completed": false
    },
    {
      "id": 19,
      "title": "optimize web-enabled synergies",
      "is_completed": false
    },
    {
      "id": 20,
      "title": "embrace extensible schemas",
      "is_completed": false
    },
    {
      "id": 21,
      "title": "generate impactful relationships",
      "is_completed": false
    },
    {
      "id": 22,
      "title": "syndicate e-business vortals",
      "is_completed": false
    },
    {
      "id": 23,
      "title": "recontextualize strategic e-services",
      "is_completed": false
    },
    {
      "id": 24,
      "title": "aggregate mission-critical solutions",
      "is_completed": true
    },
    {
      "id": 25,
      "title": "aggregate extensible systems",
      "is_completed": false
    },
    {
      "id": 26,
      "title": "unleash front-end portals",
      "is_completed": true
    },
    {
      "id": 27,
      "title": "transform interactive solutions",
      "is_completed": false
    },
    {
      "id": 28,
      "title": "grow virtual web services",
      "is_completed": false
    },
    {
      "id": 29,
      "title": "reinvent collaborative architectures",
      "is_completed": false
    },
    {
      "id": 30,
      "title": "generate dot-com e-commerce",
      "is_completed": true
    },
    {
      "id": 31,
      "title": "reintermediate extensible solutions",
      "is_completed": true
    },
    {
      "id": 32,
      "title": "optimize global models",
      "is_completed": true
    },
    {
      "id": 33,
      "title": "architect next-generation content",
      "is_completed": true
    },
    {
      "id": 34,
      "title": "transform killer markets",
      "is_completed": true
    },
    {
      "id": 35,
      "title": "engineer e-business mindshare",
      "is_completed": true
    },
    {
      "id": 36,
      "title": "integrate seamless eyeballs",
      "is_completed": false
    },
    {
      "id": 37,
      "title": "repurpose integrated e-services",
      "is_completed": true
    },
    {
      "id": 38,
      "title": "whiteboard frictionless convergence",
      "is_completed": true
    },
    {
      "id": 39,
      "title": "evolve impactful vortals",
      "is_completed": false
    },
    {
      "id": 40,
      "title": "visualize proactive niches",
      "is_completed": true
    },
    {
      "id": 41,
      "title": "reinvent sticky networks",
      "is_completed": true
    },
    {
      "id": 42,
      "title": "matrix B2C vortals",
      "is_completed": true
    },
    {
      "id": 43,
      "title": "target collaborative systems",
      "is_completed": false
    },
    {
      "id": 44,
      "title": "implement cutting-edge synergies",
      "is_completed": true
    },
    {
      "id": 45,
      "title": "incentivize impactful infomediaries",
      "is_completed": true
    },
    {
      "id": 46,
      "title": "syndicate robust metrics",
      "is_completed": true
    },
    {
      "id": 47,
      "title": "extend magnetic solutions",
      "is_completed": false
    },
    {
      "id": 48,
      "title": "orchestrate open-source vortals",
      "is_completed": false
    },
    {
      "id": 49,
      "title": "engage value-added platforms",
      "is_completed": false
    },
    {
      "id": 50,
      "title": "brand B2B models",
      "is_completed": false
    },
    {
      "id": 51,
      "title": "brand innovative e-services",
      "is_completed": false
    },
    {
      "id": 52,
      "title": "unleash mission-critical niches",
      "is_completed": true
    },
    {
      "id": 53,
      "title": "engineer cutting-edge supply-chains",
      "is_completed": false
    },
    {
      "id": 54,
      "title": "extend enterprise convergence",
      "is_completed": true
    },
    {
      "id": 55,
      "title": "seize revolutionary e-business",
      "is_completed": true
    },
    {
      "id": 56,
      "title": "innovate dot-com supply-chains",
      "is_completed": false
    },
    {
      "id": 57,
      "title": "evolve collaborative e-markets",
      "is_completed": false
    },
    {
      "id": 58,
      "title": "implement robust web services",
      "is_completed": true
    },
    {
      "id": 59,
      "title": "benchmark efficient web-readiness",
      "is_completed": true
    },
    {
      "id": 60,
      "title": "strategize seamless portals",
      "is_completed": false
    },
    {
      "id": 61,
      "title": "integrate synergistic initiatives",
      "is_completed": false
    },
    {
      "id": 62,
      "title": "reintermediate intuitive e-markets",
      "is_completed": true
    },
    {
      "id": 63,
      "title": "synthesize revolutionary synergies",
      "is_completed": false
    },
    {
      "id": 64,
      "title": "incentivize mission-critical solutions",
      "is_completed": false
    },
    {
      "id": 65,
      "title": "exploit clicks-and-mortar platforms",
      "is_completed": false
    },
    {
      "id": 66,
      "title": "transition value-added interfaces",
      "is_completed": false
    },
    {
      "id": 67,
      "title": "synthesize frictionless bandwidth",
      "is_completed": true
    },
    {
      "id": 68,
      "title": "revolutionize rich eyeballs",
      "is_completed": false
    },
    {
      "id": 69,
      "title": "facilitate wireless networks",
      "is_completed": false
    },
    {
      "id": 70,
      "title": "generate intuitive e-tailers",
      "is_completed": true
    },
    {
      "id": 71,
      "title": "transform world-class web-readiness",
      "is_completed": true
    },
    {
      "id": 72,
      "title": "aggregate efficient interfaces",
      "is_completed": false
    },
    {
      "id": 73,
      "title": "strategize best-of-breed functionalities",
      "is_completed": false
    },
    {
      "id": 74,
      "title": "deliver mission-critical ROI",
      "is_completed": true
    },
    {
      "id": 75,
      "title": "embrace real-time portals",
      "is_completed": true
    },
    {
      "id": 76,
      "title": "harness global paradigms",
      "is_completed": false
    },
    {
      "id": 77,
      "title": "productize B2C e-services",
      "is_completed": false
    },
    {
      "id": 78,
      "title": "visualize e-business infrastructures",
      "is_completed": true
    },
    {
      "id": 79,
      "title": "redefine vertical channels",
      "is_completed": true
    },
    {
      "id": 80,
      "title": "embrace collaborative markets",
      "is_completed": true
    },
    {
      "id": 81,
      "title": "recontextualize distributed e-business",
      "is_completed": false
    },
    {
      "id": 82,
      "title": "redefine robust functionalities",
      "is_completed": true
    },
    {
      "id": 83,
      "title": "benchmark granular models",
      "is_completed": false
    },
    {
      "id": 84,
      "title": "leverage 24/7 markets",
      "is_completed": false
    },
    {
      "id": 85,
      "title": "engage user-centric interfaces",
      "is_completed": true
    },
    {
      "id": 86,
      "title": "productize cross-media relationships",
      "is_completed": false
    },
    {
      "id": 87,
      "title": "target B2C systems",
      "is_completed": false
    },
    {
      "id": 88,
      "title": "scale global platforms",
      "is_completed": false
    },
    {
      "id": 89,
      "title": "synthesize back-end mindshare",
      "is_completed": false
    },
    {
      "id": 90,
      "title": "recontextualize value-added technologies",
      "is_completed": true
    },
    {
      "id": 91,
      "title": "productize world-class eyeballs",
      "is_completed": true
    },
    {
      "id": 92,
      "title": "orchestrate customized interfaces",
      "is_completed": false
    },
    {
      "id": 93,
      "title": "optimize intuitive action-items",
      "is_completed": false
    },
    {
      "id": 94,
      "title": "e-enable 24/7 systems",
      "is_completed": false
    },
    {
      "id": 95,
      "title": "strategize distributed interfaces",
      "is_completed": false
    },
    {
      "id": 96,
      "title": "aggregate web-enabled e-tailers",
      "is_completed": true
    },
    {
      "id": 97,
      "title": "transition out-of-the-box relationships",
      "is_completed": false
    },
    {
      "id": 98,
      "title": "envisioneer granular markets",
      "is_completed": true
    },
    {
      "id": 99,
      "title": "benchmark holistic infrastructures",
      "is_completed": true
    },
    {
      "id": 100,
      "title": "extend turn-key solutions",
      "is_completed": false
    },
    {
      "id": 101,
      "title": "strategize revolutionary experiences",
      "is_completed": false
    },
    {
      "id": 102,
      "title": "exploit intuitive architectures",
      "is_completed": true
    },
    {
      "id": 103,
      "title": "reinvent dot-com technologies",
      "is_completed": false
    },
    {
      "id": 104,
      "title": "iterate viral infrastructures",
      "is_completed": true
    },
    {
      "id": 105,
      "title": "maximize intuitive markets",
      "is_completed": true
    },
    {
      "id": 106,
      "title": "scale out-of-the-box solutions",
      "is_completed": true
    },
    {
      "id": 107,
      "title": "transition frictionless e-commerce",
      "is_completed": false
    },
    {
      "id": 108,
      "title": "utilize bricks-and-clicks platforms",
      "is_completed": false
    },
    {
      "id": 109,
      "title": "repurpose virtual methodologies",
      "is_completed": true
    },
    {
      "id": 110,
      "title": "facilitate strategic platforms",
      "is_completed": false
    },
    {
      "id": 111,
      "title": "whiteboard bleeding-edge infomediaries",
      "is_completed": true
    },
    {
      "id": 112,
      "title": "maximize B2B applications",
      "is_completed": true
    },
    {
      "id": 113,
      "title": "incubate 24/7 users",
      "is_completed": false
    },
    {
      "id": 114,
      "title": "deliver out-of-the-box markets",
      "is_completed": true
    },
    {
      "id": 115,
      "title": "seize cross-media architectures",
      "is_completed": false
    },
    {
      "id": 116,
      "title": "e-enable efficient e-tailers",
      "is_completed": false
    },
    {
      "id": 117,
      "title": "iterate holistic content",
      "is_completed": false
    },
    {
      "id": 118,
      "title": "whiteboard sexy methodologies",
      "is_completed": false
    },
    {
      "id": 119,
      "title": "reintermediate sticky infrastructures",
      "is_completed": false
    },
    {
      "id": 120,
      "title": "recontextualize efficient vortals",
      "is_completed": true
    },
    {
      "id": 121,
      "title": "deploy visionary supply-chains",
      "is_completed": true
    },
    {
      "id": 122,
      "title": "mesh web-enabled content",
      "is_completed": false
    },
    {
      "id": 123,
      "title": "integrate user-centric synergies",
      "is_completed": true
    },
    {
      "id": 124,
      "title": "embrace best-of-breed solutions",
      "is_completed": true
    },
    {
      "id": 125,
      "title": "architect clicks-and-mortar eyeballs",
      "is_completed": true
    },
    {
      "id": 126,
      "title": "leverage compelling e-services",
      "is_completed": true
    },
    {
      "id": 127,
      "title": "architect sticky niches",
      "is_completed": false
    },
    {
      "id": 128,
      "title": "morph best-of-breed e-business",
      "is_completed": false
    },
    {
      "id": 129,
      "title": "strategize viral portals",
      "is_completed": false
    },
    {
      "id": 130,
      "title": "empower intuitive action-items",
      "is_completed": false
    },
    {
      "id": 131,
      "title": "recontextualize efficient bandwidth",
      "is_completed": true
    },
    {
      "id": 132,
      "title": "matrix granular vortals",
      "is_completed": false
    },
    {
      "id": 133,
      "title": "repurpose granular deliverables",
      "is_completed": false
    },
    {
      "id": 134,
      "title": "syndicate synergistic infomediaries",
      "is_completed": true
    },
    {
      "id": 135,
      "title": "leverage user-centric content",
      "is_completed": false
    },
    {
      "id": 136,
      "title": "productize killer platforms",
      "is_completed": false
    },
    {
      "id": 137,
      "title": "redefine dynamic architectures",
      "is_completed": false
    },
    {
      "id": 138,
      "title": "cultivate end-to-end models",
      "is_completed": true
    },
    {
      "id": 139,
      "title": "integrate 24/7 e-commerce",
      "is_completed": false
    },
    {
      "id": 140,
      "title": "enhance sticky synergies",
      "is_completed": false
    },
    {
      "id": 141,
      "title": "transform best-of-breed infomediaries",
      "is_completed": true
    },
    {
      "id": 142,
      "title": "streamline front-end deliverables",
      "is_completed": true
    },
    {
      "id": 143,
      "title": "enhance scalable systems",
      "is_completed": false
    },
    {
      "id": 144,
      "title": "optimize world-class vortals",
      "is_completed": true
    },
    {
      "id": 145,
      "title": "transform collaborative relationships",
      "is_completed": false
    },
    {
      "id": 146,
      "title": "synthesize dot-com metrics",
      "is_completed": true
    },
    {
      "id": 147,
      "title": "expedite out-of-the-box content",
      "is_completed": false
    },
    {
      "id": 148,
      "title": "morph holistic content",
      "is_completed": true
    },
    {
      "id": 149,
      "title": "envisioneer bleeding-edge technologies",
      "is_completed": true
    },
    {
      "id": 150,
      "title": "recontextualize rich portals",
      "is_completed": true
    },
    {
      "id": 151,
      "title": null,
      "is_completed": null
    },
    {
      "id": 152,
      "title": null,
      "is_completed": null
    },
    {
      "id": 153,
      "title": "Test 2",
      "is_completed": false
    },
    {
      "id": 155,
      "title": "synthesize one-to-one action-items",
      "is_completed": true
    },
    {
      "id": 156,
      "title": "synthesize one-to-one action-items",
      "is_completed": true
    },
    {
      "id": 157,
      "title": "synthesize one-to-one action-items",
      "is_completed": true
    },
    {
      "id": 158,
      "title": "synthesize one-to-one action-items",
      "is_completed": true
    },
    {
      "id": 159,
      "title": "synthesize one-to-one action-items",
      "is_completed": true
    },
    {
      "id": 160,
      "title": "synthesize one-to-one action-items",
      "is_completed": true
    },
    {
      "id": 161,
      "title": "synthesize one-to-one action-items",
      "is_completed": true
    },
    {
      "id": 162,
      "title": "synthesize one-to-one action-items",
      "is_completed": true
    },
    {
      "id": 163,
      "title": "synthesize one-to-one action-items",
      "is_completed": true
    },
    {
      "id": 164,
      "title": "synthesize one-to-one action-items",
      "is_completed": true
    }
  ]
}
```



=================================================================================
##  

#### DELETE /todos/164



### Query Parameters
| Parameter | Value |
| --------- | ----- |
| id | 164 |

### Response
**Status: 200**

**Response Headers**

| Field | Value |
| ----- | ----- |
| X-Frame-Options | SAMEORIGIN |
| X-XSS-Protection | 1; mode=block |
| X-Content-Type-Options | nosniff |
| Set-Cookie | request_method=DELETE; path=/ |
| Content-Type | application/json; charset=utf-8 |

**JSON Example**
```json
{
}
```



=================================================================================
##  

#### PUT /todos/165



### Query Parameters
| Parameter | Value |
| --------- | ----- |
| todo | {"title"=>"Valid title", "is_completed"=>false} |
| id | 165 |

### Response
**Status: 200**

**Response Headers**

| Field | Value |
| ----- | ----- |
| X-Frame-Options | SAMEORIGIN |
| X-XSS-Protection | 1; mode=block |
| X-Content-Type-Options | nosniff |
| Set-Cookie | request_method=PUT; path=/ |
| Content-Type | application/json; charset=utf-8 |

**JSON Example**
```json
{
  "todo": {
    "id": 165,
    "title": "Valid title",
    "is_completed": false
  }
}
```



=================================================================================
##  

#### PUT /todos/165



### Query Parameters
| Parameter | Value |
| --------- | ----- |
| todo | {"title"=>"Valid title", "is_completed"=>false} |
| id | 165 |

### Response
**Status: 200**

**Response Headers**

| Field | Value |
| ----- | ----- |
| X-Frame-Options | SAMEORIGIN |
| X-XSS-Protection | 1; mode=block |
| X-Content-Type-Options | nosniff |
| Set-Cookie | request_method=PUT; path=/ |
| Content-Type | application/json; charset=utf-8 |

**JSON Example**
```json
{
  "todo": {
    "id": 165,
    "title": "Valid title",
    "is_completed": false
  }
}
```



=================================================================================
