```reason
/*
|--------------------------------------|
| Menu                         Profile |
=======================================|
| Link   | Title                     : |
| Link   |                             |
| Link   | /----\ /----\ /----\ /----\ |
| Link   | |    | |    | |    | |    | |
|        | \----/ \----/ \----/ \----/ |
| Link   | /----\ /----\ /----\        |
| Link   | |    | |    | |    |        |
|        | \----/ \----/ \----/        |
|        |                             |
|        |-----------------------------|
|        | Footer                      |
|======================================|
*/

<Col>
  <Row padding=S2>
    <Button align=Start label="Menu" />
    <Popover
      align=End
      toggle=profileLink
      content=profileMenu
      alignMenu=Right
    />
  </Row>
  <Row height=Fill>
    <Col width={Size.px(300)}>
      <Link action=changePage(Overview) label="Overview" />
      <Link action=changePage(Accounts) label="Accounts" />
      <Link action=changePage(Contacts) label="Contacts" />
      <Link action=changePage(Reports) label="Reports" />
    </Col>
    <Col width=Fill>
      <Row>
        <H1 width=Fill text="Contacts" />
        <ButtonGroup>
          <Button action=showTable><Icon icon=Table /></Button>
          <Button action=showCards><Icon icon=Grid /></Button>
        </ButtonGroup>
      </Row>
      <WrappedRow height=Fill spacing=S3>
        ...cards
      </WrappedRow>
      <Footer>
        footerContent
      </Footer>
    </Col>
  </Row>
</Col>

/*
// Primary SE corner matches child NE corner
   [   ]
|------|
|      |
|      |
|------|

// Primary SW corner matches child NW corner
[     ]
[  ]
*/
module Popover = {
  type align =
    | Left
    | Center
    | Right;

  let make = (~toggle, ~content, ~alignMenu=Left, _) => {
    let (primaryCorner, childCorner) =
      switch (alignMenu) {
      | Left => (SW, NW)
      | Center => (S, N)
      | Right => (SE, NE)
      };

    /* TODO: corner is a bad name because centers work too */
    <Overlap primaryCorner childCorner>
     ...(toggle, content)
    </Overlap>
  };
};
```
