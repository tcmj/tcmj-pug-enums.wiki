# [FluentAPI] Static Usage Examples 

## Example01
Minimalistic fluent example using a anonymous static data provider
We use a very simplistic ClassBuilder implementation called StringBufferEnumBuilder
And to get something we export the result on the console through the ReportingEnumExporter

    Fluent.builder()
        .dataProvider(() -> {
          EnumData model = new EnumData();
          model.getData().add(NameTypeValue.of("RED"));
          model.getData().add(NameTypeValue.of("GREEN"));
          model.getData().add(NameTypeValue.of("BLUE"));
          return model;
        })
        .classBuilder(new StringBufferEnumBuilder().withName("org.my.data.Colors"))
        .enumExporter(new ReportingEnumExporter(SYSTEM_OUT))
        .build();

Output (Console):

    package org.my.data;

    public enum Colors {
      RED,
      GREEN,
      BLUE;
    }






