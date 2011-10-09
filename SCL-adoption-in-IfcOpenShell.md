[IfcOpenShell](http://ifcopenshell.org) is a free open source LGPL [IFC](http://en.wikipedia.org/wiki/Industry_Foundation_Classes) implementation. IFC is a soon-to-be ISO standard based on STEP, used to exchange building and construction data. IfcOpenShell works with a quick and dirty IFC-parser, but is now in the process of migrating to SCL in order to provide more robust STEP support.

## Points of interest
1. **Lazy loading**.
IFC files can easily grow over 100mb in file size, the multidisciplinary nature of IFC makes that often only a subset of the file is relevant for a specific context, therefore the feasibility of bringing lazy loading to SCL could be investigated.
2. **Type checking**.
For the way IfcOpenShell works it is necessary to query for instances taking the inheritance graph into account that is defined in the EXPRESS schema.

## Progress
1. It seems STEPfile::ReadData1() and STEPfile::ReadData2() are already separate functions that are used to parse the p21 file. Perhaps it'd work to skip STEPfile::ReadData2(), but instead storing the istream::tellg() file offset in the Application_instance class and calling STEPfile::ReadInstance() after calling istream::seekg() when
the Application_instance is requested.
2. It'd be nice if InstMgr::GetApplication_instance() could be extended to also return subtypes of the requested keyword. The way this works now in IfcOpenShell is that when an entity is parsed it is stored in a std::map for each of its supertypes.