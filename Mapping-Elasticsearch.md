Ein Index in Elasticsearch ist eine Sammlung von Dokumenten mit ähnlichen Eigenschaften und wird durch einen Namen identifiziert.Dieser Name wird verwendet, um bei der Durchführung von Indexierungs-, Such-, Aktualisierungs- und Löschoperationen mit den darin enthaltenen Dokumenten auf den Index zu verweisen.

Folgendes ist ein Mapping für Gemälde in der Datei **"painting_index.js"** :

```javascript
    index: "cranach_painting",
    body: {
        mappings: {
            properties: {
                langCode: {type: "keyword"},
                involvedPersons: {
                    type: "nested",
                    properties: {
                        id: {type: "keyword"},
                        role: {type: "keyword"},
                        name: {
                            type: "text",
                            fields: {
                                raw: {
                                    type: "keyword"
                                }
                            }
                        },
                        prefix: {type: "keyword"},
                        suffix: {type: "keyword"},
                        nameType: {type: "keyword"},
                        alternativeName: {type: "text"},
                        remarks: {type: "text"},
                        date: {type: "keyword"},
                        isUnknown: {type: "boolean"},
                    }
                },
                involvedPersonsNames: {
                    type: "nested",
                    properties: {
                        constituentId: {type: "keyword"},
                        details: {
                            type: "nested",
                            properties: {
                                name: {
                                    type: "text",
                                    fields: {
                                        raw: {
                                            type: "keyword"
                                        }
                                    }
                                },
                                nameType: {type: "text"},
                            }
                        },
                    }
                },
                titles: {
                    type: "nested",
                    properties: {
                        type: {type: "keyword"},
                        title: {type: "text"},
                        remarks: {type: "text"}
                    }
                },
                classification: {
                    type: "object",
                    properties: {
                        classification: {type: "keyword"},
                        condition: {type: "text"}
                    }
                },
                objectName: {type: "keyword"},
                inventoryNumber: {type: "keyword"},
                objectId: {type: "integer"},
                isVirtual: {type: "boolean"},
                dimensions: {type: "text"},
                dating: {
                    type: "object",
                    properties: {
                        dating: {type: "keyword"},
                        begin: {type: "integer"},
                        end: {type: "integer"},
                        remarks: {type: "text"},
                    }
                },
                historicEventInformations: {
                    type: "nested",
                    properties: {
                        eventType: {type: "keyword"},
                        text: {type: "text"},
                        remarks: {type: "text"},
                        begin: {type: "integer"},
                        end: {type: "integer"},
                    }
                },
                description: {type: "text"},
                provenance: {type: "text"},
                medium: {type: "text"},
                signature: {type: "text"},
                inscription: {type: "keyword"},
                markings: {type: "text"},
                relatedWorks: {type: "text"},
                exhibitionHistory: {type: "text"},
                bibliography: {type: "text"},
                references: {
                    type: "nested",
                    properties: {
                        reprints: {
                            type: "object",
                            properties: {
                                text: {type: "text"},
                                inventoryNumber: {type: "keyword"},
                                remark: {type: "text"},
                            }
                        },
                        relatedWorks: {
                            type: "object",
                            properties: {
                                text: {type: "text"},
                                inventoryNumber: {type: "keyword"},
                                remark: {type: "text"},
                            }
                        },
                    }
                },
                secondaryReferences: {
                    type: "nested",
                    properties: {
                        reprints: {
                            type: "object",
                            properties: {
                                text: {type: "text"},
                                inventoryNumber: {type: "keyword"},
                                remark: {type: "text"},
                            }
                        },
                        relatedWorks: {
                            type: "object",
                            properties: {
                                text: {type: "text"},
                                inventoryNumber: {type: "keyword"},
                                remark: {type: "text"},
                            }
                        },
                    }
                },
                additionalTextInformation: {
                    type: "nested",
                    properties: {
                        type: {type: "keyword"},
                        text: {type: "text"},
                        date: {type: "keyword"},
                        year: {type: "keyword"},
                        author: {type: "keyword"},
                    }
                },
                publications: {
                    type: "nested",
                    properties: {
                        title: {type: "keyword"},
                        pageNumber: {type: "keyword"},
                        referenceId: {type: "keyword"},
                    }
                },
                keywords: {type: "keyword"},
                locations: {
                    type: "nested",
                    properties: {
                        type: {type: "keyword"},
                        term: {type: "keyword"},
                        path: {type: "keyword"},
                    }
                },
                repository: {type: "text"},
                owner: {type: "text"},
                sortingNumber: {type: "keyword"},
                catalogWorkReferences: {
                    type: "nested",
                    properties: {
                        description: {type: "text"},
                        referenceNumber: {type: "keyword"},
                        remarks: {type: "text"},
                    }
                },
                structuredDimension: {
                    type: "nested",
                    properties: {
                        element: {type: "keyword"},
                        width: {type: "keyword"},
                        height: {type: "keyword"},
                    }
                },
                images: {
                    type: "nested",
                    properties: {
                        info: {
                            type: "nested",
                            properties: {
                                maxDimensions: {
                                    type: "object",
                                    properties: {
                                        width: {type: "integer"},
                                        height: {type: "integer"}
                                    }
                                }
                            }
                        },
                        sizes: {
                            type: "nested",
                            properties: {
                                xs: {
                                    type: "object",
                                    properties: {
                                        width: {type: "integer"},
                                        height: {type: "integer"},
                                        src: {type: "keyword"}
                                    }
                                },
                                s: {
                                    type: "object",
                                    properties: {
                                        width: {type: "integer"},
                                        height: {type: "integer"},
                                        src: {type: "keyword"}
                                    }

                                },
                                m: {
                                    type: "object",
                                    properties: {
                                        width: {type: "integer"},
                                        height: {type: "integer"},
                                        src: {type: "keyword"}
                                    }

                                },
                                l: {
                                    type: "object",
                                    properties: {
                                        width: {type: "integer"},
                                        height: {type: "integer"},
                                        src: {type: "keyword"}

                                    }
                                },
                                xl: {
                                    type: "object",
                                    properties: {
                                        width: {type: "integer"},
                                        height: {type: "integer"},
                                        src: {type: "keyword"}
                                    }
                                },
                            }
                        }
                    }
                },
            }
        }
    }

}

```

Folgendes ist ein Mapping für Grafiken in der Datei **"graphic_index.js"** :

```javascript
    index: "cranach_graphic",
    body: {
        mappings: {
            properties: {
                langCode: {type: "keyword"},
                involvedPersons: {
                    type: "nested",
                    properties: {
                        id: {type: "keyword"},
                        role: {type: "keyword"},
                        name: {
                            type: "text",
                            fields: {
                                raw: {
                                    type: "keyword"
                                }
                            }
                        },
                        prefix: {type: "keyword"},
                        suffix: {type: "keyword"},
                        nameType: {type: "keyword"},
                        alternativeName: {type: "text"},
                        remarks: {type: "text"},
                        date: {type: "keyword"},
                        isUnknown: {type: "boolean"},
                    }
                },
                involvedPersonsNames: {
                    type: "nested",
                    properties: {
                        constituentId: {type: "keyword"},
                        details: {
                            type: "nested",
                            properties: {
                                name: {
                                    type: "text",
                                    fields: {
                                        raw: {
                                            type: "keyword"
                                        }
                                    }
                                },
                                nameType: {type: "keyword"},
                            }
                        },
                    }
                },
                titles: {
                    type: "nested",
                    properties: {
                        type: {type: "keyword"},
                        title: {type: "text"},
                        remarks: {type: "text"}
                    }
                },
                classification: {
                    type: "object",
                    properties: {
                        classification: {type: "keyword"},
                        condition: {type: "text"}
                    }
                },
                conditionLevel: {type: "integer"},
                objectName: {type: "keyword"},
                inventoryNumber: {type: "keyword"},
                objectId: {type: "integer"},
                isVirtual: {type: "boolean"},
                dimensions: {type: "text"},
                dating: {
                    type: "object",
                    properties: {
                        dating: {type: "keyword"},
                        begin: {type: "integer"},
                        end: {type: "integer"},
                        remarks: {type: "text"},

                    }
                },
                historicEventInformations: {
                    type: "nested",
                    properties: {
                        eventType: {type: "keyword"},
                        text: {type: "text"},
                        remarks: {type: "text"},
                        begin: {type: "integer"},
                        end: {type: "integer"},
                    }
                },
                description: {type: "text"},
                provenance: {type: "text"},
                medium: {
                    type: "text",
                    fields: {
                        raw: {
                            type: "keyword"
                        }
                    }
                },
                signature: {type: "text"},
                inscription: {type: "keyword"},
                markings: {type: "text"},
                relatedWorks: {type: "text"},
                exhibitionHistory: {type: "text"},
                bibliography: {type: "text"},
                references: {
                    type: "nested",
                    properties: {
                        reprints: {
                            type: "object",
                            properties: {
                                text: {type: "text"},
                                inventoryNumber: {type: "keyword"},
                                remark: {type: "text"},
                            }
                        },
                        relatedWorks: {
                            type: "object",
                            properties: {
                                text: {type: "text"},
                                inventoryNumber: {type: "keyword"},
                                remark: {type: "text"},
                            }
                        },
                    }
                },
                additionalTextInformation: {
                    type: "nested",
                    properties: {
                        type: {type: "keyword"},
                        text: {type: "text"},
                        date: {type: "keyword"},
                        year: {type: "keyword"},
                        author: {type: "keyword"},
                    }
                },
                publications: {
                    type: "nested",
                    properties: {
                        title: {type: "keyword"},
                        pageNumber: {type: "keyword"},
                        referenceId: {type: "keyword"},
                    }
                },
                keywords: {type: "keyword"},
                locations: {
                    type: "nested",
                    properties: {
                        type: {type: "keyword"},
                        term: {type: "keyword"},
                        path: {type: "keyword"},
                    }
                },
                repository: {
                    type: "text",
                    fields: {
                        raw: {
                            type: "keyword"
                        }
                    }
                },
                owner: {
                    type: "text",
                    fields: {
                        raw: {
                            type: "keyword"
                        }
                    }
                },
                sortingNumber: {type: "keyword"},
                catalogWorkReferences: {
                    type: "nested",
                    properties: {
                        description: {type: "text"},
                        referenceNumber: {type: "keyword"},
                        remarks: {type: "text"},
                    }
                },
                structuredDimension: {
                    type: "nested",
                    properties: {
                        element: {type: "keyword"},
                        width: {type: "keyword"},
                        height: {type: "keyword"},
                    }
                },
                images: {
                    type: "nested",
                    properties: {
                        info: {
                            type: "nested",
                            properties: {
                                maxDimensions: {
                                    type: "object",
                                    properties: {
                                        width: {type: "integer"},
                                        height: {type: "integer"}
                                    }
                                }
                            }
                        },
                        sizes: {
                            type: "nested",
                            properties: {
                                xs: {
                                    type: "object",
                                    properties: {
                                        width: {type: "integer"},
                                        height: {type: "integer"},
                                        src: {type: "keyword"}
                                    }
                                },
                                s: {
                                    type: "object",
                                    properties: {
                                        width: {type: "integer"},
                                        height: {type: "integer"},
                                        src: {type: "keyword"}
                                    }

                                },
                                m: {
                                    type: "object",
                                    properties: {
                                        width: {type: "integer"},
                                        height: {type: "integer"},
                                        src: {type: "keyword"}
                                    }

                                },
                                l: {
                                    type: "object",
                                    properties: {
                                        width: {type: "integer"},
                                        height: {type: "integer"},
                                        src: {type: "keyword"}

                                    }

                                },
                                xl: {
                                    type: "object",
                                    properties: {
                                        width: {type: "integer"},
                                        height: {type: "integer"},
                                        src: {type: "keyword"}
                                    }
                                },
                            }
                        }
                    }
                },
            }
        }
    }
}
```