## Pass svg as props

```
interface Props {
  svgElement: React.ReactElement<React.SVGProps<SVGElement>>;
}
const SVGWrapper: React.FC<Props> = ({ svgElement }) => (
  <div>
    {svgElement}
  </div>
);
```

## Equivalent syntax for adding a classname on condition
```
<FilterButton
 key={tab.id}
 {...tab}
 activeFilter={activeFilter}
 handleTabClick={handleTabClick}
 className={classNames({ [styles['filter-icon-first']]: index === 0 })}/>


<FilterButton
 key={tab.id}
 {...tab}
 activeFilter={activeFilter}
 handleTabClick={handleTabClick}
 className={index === 0 ? styles['filter-icon-first'] : undefined}/>


interface FilterButtonProps{
     activeFilter: string;
     handleTabClick: (value: FilterKeyType) => void;
     className?: string;
}

index === 0 ? styles['filter-icon-first'] : undefined

