### 들어가며
최근 프로젝트에 새로운 기능을 추가하고 더 좋은 프로젝트로 만들기 위해 팀원 들과 함께 많은 고민을 하고 있다. 주로 내가 키워드를 찾고 팀원들이 그 키워드에 대해 조사 및 정리, 회의 시간에 취합하여 의사 결정 식으로 진행하고 있다. 그러다보니 팀원들의 기술 블로그 글은 늘어나는데 나는 전혀 늘어나지 않고 있다. 그래서 오늘 깃허브 위키를 써보자는 의견이 나왔을 때, 꼭 내가 첫 위키 글을 쓰자! 다짐을 했고 지금 글을 쓰고 있다.

### 무엇을 쓸까?
이번 북마크 테이블 설계할 때, 팀원들과 고민한 내용을 써보려고 한다. 북마크 기능은 간단하다. 사용자가 뉴스 키워드를 검색할 때 입력한 포함, 제외 키워드들을 북마크로 저장하여 나중에도 재사용할 수 있도록 해주는 기능이다.

북마크 기능의 제한 조건은 아래와 같다.
- 유저 한 명당 한 개의 북마크를 저장할 수 있다.
- 포함, 제외 키워드는 각각 최대 10개를 저장할 수 있다.
- 키워드에 빈 칸은 포함되지 않는다.

### 초기 데이터베이스 구조
초기 데이터베이스 구조는 아래와 같다.

- 북마크 테이블은 "user_id", "keyword", "is_include" 세 개의 속성을 가지고 있다.
- 유저는 최대 20개의 북마크 테이블 row를 가질 수 있다(포함 인 경우 10개, 제외 인 경우 10개)
- 유저와 북마크는 일대다 관계다

<img width="527" alt="image" src="https://user-images.githubusercontent.com/66009926/187753887-99264009-b542-484e-b56f-f68f6ce3c056.png">

엑셀로 나타내면 아래와 같다.

<img width="520" alt="image" src="https://user-images.githubusercontent.com/66009926/187754319-d769c095-009e-43fc-9465-56d7b65fd597.png">

별 문제 없어보이는 테이블 구조지만 아래와 같은 문제가 있다.

- 최대 키워드 개수 제한을 위해 북마크 값 변경이 있을 때마다 COUNT 쿼리를 날려야한다.
- 위와 비슷한 문제로 포함 10개, 제외 10개 개수를 맞추기 위해 COUNT 쿼리를 자주 날려야한다.
- N+1 문제가 발생한다.

### 현재 테이블 구조
위 문제를 해결하기 위해서 우리는 아래 게시글을 참고해서 새로운 테이블 구조를 설계했다.

[[java] JPA에서 List <String> 유형의 속성을 유지하는 방법은 무엇입니까?](http://daplus.net/java-jpa%EC%97%90%EC%84%9C-list-string-%EC%9C%A0%ED%98%95%EC%9D%98-%EC%86%8D%EC%84%B1%EC%9D%84-%EC%9C%A0%EC%A7%80%ED%95%98%EB%8A%94-%EB%B0%A9%EB%B2%95%EC%9D%80-%EB%AC%B4%EC%97%87%EC%9E%85/)

- 북마크 테이블은 "user_id", "include_keyword", "exclude_keyword" 세 개의 속성을 가지고 있다.
- "include_keyword"와"exclude_keyword" 는 각각 10개의 키워드로 이뤄진 하나의 String이며 키워드들은 ","로 구분된다.
- 유저와 북마크는 일대일 관계다

<img width="582" alt="image" src="https://user-images.githubusercontent.com/66009926/187761161-724a3f9b-d6d0-4010-a165-78941c6cc3f5.png">


엑셀로 나타내면 아래와 같다.

<img width="650" alt="image" src="https://user-images.githubusercontent.com/66009926/187760871-569be3c2-8c50-4d5a-8b21-80ce38ed9092.png">

이 테이블 구조의 핵심 아이디어는 **"데이터베이스에서는 하나의 String으로 관리하고 ORM에선 split을 통해 List<String>으로 변환하여 사용한다."** 이다.

위 테이블을 Entity로 바꾸면 아래와 같다.

```java
public class Bookmark {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String includeKeywordList;
    private String excludeKeywordList;

    public List<String> getIncludeKeywordList() {
        return Arrays.asList(includeKeywordList.split(","));
    }

    public List<String> getExcludeKeywordList() {
        return Arrays.asList(excludeKeywordList.split(","));
    }

    public void setIncludeKeywordList(List<String> keywordList) {
        this.includeKeywordList = String.join(",", keywordList);
    }

    public void setExcludeKeywordList(List<String> keywordList) {
        this.excludeKeywordList = String.join(",", keywordList);
    }

}
```

Getter와 Setter를 보면, String을 List<String>으로 변환하는 것을 볼 수 있다.
이 방식을 사용하면 아래와 같은 이점을 얻을 수 있었다.

- List의 length를 사용할 수 있기 때문에 COUNT 쿼리를 날리지 않고도 쉽게 20개, 10개씩 개수를 제한할 수 있다.
- User와 Bookmark는 1대1 관계여서 N+1 문제가 발생하지 않는다.
- 유저당 한 개의 Bookmark Row가 생겨서 이전 테이블 구조와 비교했을 때 공간복잡도가 개선된다(큰 차이가 나지 않지만)

### 그렇다면 단점은?
새로운 테이블 구조로 우리는 기존의 문제를 해결할 수 있었다. 그렇다면 이 방식으로 했을 때, 차후 일어날 수 있는 문제는 없을까??
우선 북마크에서 키워드 관련 통계나 필터링에 있어서 LIKE 를 사용해야한다.(또는 Full text index를 사용해야한다.)

예를 들어 북마크 포함 키워드에서 '정치'라는 키워드를 가진 유저의 수를 계산해야 한다면 정치라는 키워드가 중간에 들어가있을 경우를 고려하여 LIKE %정치% 쿼리를 써야한다.
즉 Full table scan이 발생한다. 물론 Fulltext index를 거는 방법도 있지만 초기의 데이터베이스 구조의 경우, GROUP BY를 쓰면 쉽게 해결되는 문제이기 때문에 비효율적으로 보인다.

### 결론
북마크 테이블을 설계할 때, 유저와 북마크 1대 다 관계를 가진 테이블로 설계했다. 그러니까 N+1, 갯수 제한을 위한 잦은 COUNT 쿼리 문제가 발생했고, 새로운 테이블 구조, 데이터베이스에는 단일 String으로 저장하고 ORM에선 stopword로 split하여 List 형태로 쓰는 방식으로 구조를 개선했다. 그로 인해 N+1과 잦은 COUNT 쿼리 문제를 해결했으나 통계나 필터링 쪽에서는 효율이 더 떨어질 것으로 예상된다.

다만 현재 북마크 관련 통계 및 필터링 기능 구현에 대한 계획이 없기 때문에 현재는 새로운 테이블 구조가 더 효율적이라고 판단하였다.

---

글 마무리를 어떻게 해야할 지 모르겠다. 별 거 아닌 내용일 수 있겠지만 나에겐 나름 센세이션한 내용이라 정리하고 싶었다. 예전에는 어떻게 하면 더 효율적인 쿼리를 짤 수 있는 테이블 구조를 만들 수 있을까?? 고민했다. 실제로 북마크 초기 테이블 구조를 설계할 때도 똑같이 고민했다. 그러나 ORM 또는 프로그래밍 언어를 고민했을 때, 테이블 구조는 또 달라질 수 있다는 것을 깨달았다. 그래서 기존, 또는 이전 프로젝트에서 설계한 몇몇 테이블 구조도 이런 식으로 바꾸면 더 효율적이겠다라는 생각이 들었고 쿼리 중심의 데이터베이스 설계 방식에서 ORM 방식을 고려한 테이블 설계도 고려할 수 있게 됐다.

잊지 않기 위해서 정리한다!! 땅땅땅 끝