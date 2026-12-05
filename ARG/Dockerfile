ARG version
FROM almalinux:${version:-9}
ARG course="docker" \
    trainer="krishna" \
    duration="10hrs"
ENV course=${course} \
    trainer=${trainer}
RUN echo "Course is:${course} and the trainer is:${trainer}, Version: ${version}"
CMD ["sleep", "200"]