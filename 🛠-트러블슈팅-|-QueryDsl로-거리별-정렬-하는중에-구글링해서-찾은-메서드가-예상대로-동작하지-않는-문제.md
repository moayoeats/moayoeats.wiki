# QueryDsl로 거리별 정렬 하는중에 구글링해서 찾은 메서드가 예상대로 동작하지 않음

@Override
    public List<Post> getPostsByDistance(int page, User viewer) {

        QPost post = QPost.post;

        //Pageable pageable = PageRequest.of(page, 10);

        QueryResults<Post> results = jpaQueryFactory
            .selectFrom(post)
            .orderBy((post.latitude.subtract(viewer.getLatitude()))
                .add(post.longitude.subtract(viewer.getLongitude()))
                .desc())
            .offset(pageable.getOffset())
            .limit(pageable.getPageSize())
            .fetchResults();

        List<Post> closestPosts = results.getResults();
        return closestPosts;
    }
거리별 정렬 알고리즘을 일단 테스트용으로 저렇게 짜두고

제곱의 합으로 변경하는 과정에서 문제가 발생함

이제 단순한 합으로 하지 않고 제곱을 하려고 구글링을 했더니 라이브러리가 나와서

http://querydsl.com/static/querydsl/4.2.1/apidocs/com/querydsl/core/types/dsl/MathExpressions.html

여기 가서 제곱 메서드 찾아서 쓰기로 함

static <A extends Number & Comparable<?>>
NumberExpression<Double>	power(Expression<A> num, int exponent)
Create a power(num, exponent) expression
이런 게 있어서 시도해봄

@Override
    public List<Post> getPostsByDistance(int page, User viewer) {

        QPost post = QPost.post;

        Pageable pageable = PageRequest.of(page, 5);

        QueryResults<Post> results = jpaQueryFactory
            .selectFrom(post)
            .orderBy(power(post.latitude.subtract(viewer.getLatitude()),2)
                .add(power(post.longitude.subtract(viewer.getLongitude()),2))
                .desc())
            .offset(pageable.getOffset())
            .limit(pageable.getPageSize())
            .fetchResults();

        List<Post> closestPosts = results.getResults();
        return closestPosts;
    }
이렇게 하니까 다음과 같은 에러가 발생함

org.hibernate.query.SemanticException: Operand of + is of type 'java.lang.Object' which is not a numeric type (it is not an instance of 'java.lang.Number', 'java.time.Temporal', or 'java.time.TemporalAmount')
원래 잘 돌아가던 subtract만 있을 경우의 리턴 타입은 다음과 같다

public <N extends Number & Comparable<?>> NumberExpression<T> subtract(N right) {
        return Expressions.numberOperation(getType(), Ops.SUB, mixin, ConstantImpl.create(right));
    }
power의 리턴 타입은 다음과 같다

static <A extends Number & Comparable<?>>
똑같아보임

문제는 add 메서드에 parameter로 들어가야 하는건 Expression인데 Number타입이 들어가버려서 발생하는 것 같았다

그러나 subtract와 power의 리턴 타입이 똑같아 보이는데 왜 문제인지는 알 수 없었다

public <N extends Number & Comparable<?>> NumberExpression<T> add(Expression<N> right) {
        return Expressions.numberOperation(getType(), Ops.ADD, mixin, right);
    }
그래서 다른 방법은 뭐가 있을까 고민하다가 add가 있는데 곱하기 함수도 있지 않을까 싶어서

해결 : .을 찍어보니까 multiply가 나와서 그걸로 제곱을 구현함

.orderBy(((post.latitude.subtract(user.getLatitude())).multiply(
                    (post.latitude.subtract(user.getLatitude())))
                .add((post.longitude.subtract(user.getLongitude())).multiply(
                    (post.longitude.subtract(user.getLongitude())))))
                .asc())
잘 동작했다