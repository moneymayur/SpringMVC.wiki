Welcome to the SpringMVC wiki!

Loose Coupling

What is tight coupling?

public class ComplexAlgorithmImpl{

BubbleSortAlgorithm sortAlgo = new BubbleSortAlgorithm();

}

Loose Coupling

@Component
public class ComplexAlgoImpl{

@Autowired
SortAlgo sortAlgo;

}

public interface SortAlgo{

public int[] sort(int[] numbers);
]

public BubbleSort implements SortAlgo{}

public QuickSort implements SortAlgo{}


Inversion of Control

Control is in the hands of dependency injection or in the hands of the user who will create the bean.